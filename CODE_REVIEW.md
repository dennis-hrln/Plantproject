# 🌱 Arduino Plant Watering System - Code Review

**Review Date:** December 25, 2025  
**Reviewer:** Embedded Systems Engineer  
**Project:** PlatformIO-based plant watering system

## System Overview
- Capacitive soil moisture sensor
- DS1302 RTC module
- I2C LCD display (16x2)
- SD card for data logging
- Water pump control
- Two-button interface

---

## main.cpp

### 🐛 Bugs

| Issue | Severity | Explanation |
|-------|----------|-------------|
| **millis() overflow not handled** | Medium | `last_frame_time + (1000/fps) < millis()` will fail after ~49 days when millis() overflows. |
| **ISR button debounce missing** | Medium | Hardware interrupts on RISING edge without debounce cause multiple triggers from contact bounce. |

**Fix for millis overflow:**
```cpp
// Change from:
if (last_frame_time + (1000/fps) < millis())
// To:
if (millis() - last_frame_time >= (1000/fps))
```

**Fix for debounce in ISR:**
```cpp
volatile unsigned long last_next_interrupt = 0;
volatile unsigned long last_select_interrupt = 0;
const unsigned long DEBOUNCE_MS = 50;

void check_next_button() {
    if (millis() - last_next_interrupt > DEBOUNCE_MS) {
        next_button_pressed = true;
        last_next_interrupt = millis();
    }
}
```

### ⚠️ Risks

| Issue | Severity | Why It Matters |
|-------|----------|----------------|
| **No pump timeout** | High | If sensor fails wet, pump could run indefinitely, flooding plants or burning out. |
| **No watchdog timer** | Medium | If code hangs (e.g., SD card issue), system becomes unresponsive—plants could die. |
| **No sensor validation** | Medium | ADC reading of 0 or 1023 likely means disconnected sensor, but not detected. |

### 💡 Improvements

1. **Add watchdog timer for safety:**
```cpp
#include <avr/wdt.h>
// In setup():
wdt_enable(WDTO_8S); // 8-second watchdog
// In loop():
wdt_reset(); // Feed the dog
```

2. Pin definitions already use `const` ✓

3. Initialize `last_frame_time` to 0 before `setup()` completes

---

## plant.cpp

### 🐛 Bugs

| Issue | Line | Explanation |
|-------|------|-------------|
| **Blocking `delay()` during watering** | 74 | `delay(100 * water_amount)` blocks everything. With `water_amount=25`, that's 2.5 seconds of unresponsiveness. |
| **Double timing check redundancy** | 71, 89 | `watering()` checks 20s minimum, but `humidity_control()` uses `time_between_watering` (60s). The 20s check is always passed. |
| **Swapped `sensor_wet`/`sensor_dry` defaults** | 9-10 | Defaults are `sensor_wet=1023` and `sensor_dry=0`, but capacitive sensors typically read LOW when wet. |

**Critical Logic Issue:**
```cpp
// In constructor:
this->sensor_wet = 1023;  // Wrong! Wet = LOW ADC
this->sensor_dry = 0;     // Wrong! Dry = HIGH ADC
```

This means without calibration, `map()` will invert readings! Your calibration in main.cpp (`wet=186, dry=505`) fixes it, but the defaults are dangerous if someone forgets to calibrate.

### ⚠️ Risks

| Issue | Severity | Why It Matters |
|-------|----------|----------------|
| **No maximum pump runtime** | Critical | If the moisture sensor fails, pump runs every `time_between_watering` indefinitely. |
| **No pump rest period enforcement** | High | Rapid cycling damages pumps and solenoid valves. |
| **Calibration uses blocking delay** | Medium | 30-second blocking calibration freezes entire system. |

### 💡 Improvements

1. **Add pump runtime limit:**
```cpp
void plant::watering(int motor_pin, int water_amount) {
    const unsigned long MAX_PUMP_TIME = 5000; // 5 seconds max
    unsigned long pump_duration = min(100UL * water_amount, MAX_PUMP_TIME);
    
    digitalWrite(motor_pin, HIGH);
    delay(pump_duration);  // Consider non-blocking in future
    digitalWrite(motor_pin, LOW);
    this->last_watered = millis();
}
```

2. **Add sensor sanity check:**
```cpp
int plant::measure_humidity(int sensor_pin) {
    int raw = analogRead(sensor_pin);
    
    // Detect disconnected sensor
    if (raw < 10 || raw > 1015) {
        Serial.println(F("WARNING: Sensor may be disconnected!"));
        return -999; // Error code
    }
    // ... rest of function
}
```

---

## sd_card.cpp

### 🐛 Bugs

| Issue | Line | Explanation |
|-------|------|-------------|
| **`file.close()` outside if-block** | 98 | File is only opened inside the timing condition, but `close()` is called every loop iteration on an invalid file handle. |
| **Unreachable code** | 110-117 | Triple `return` statements make the data printing code unreachable. |
| **CSV header only written on first file** | 59 | `init` flag is per-instance, but each new day creates a new file that lacks the header. |

**Critical File Handling Bug:**
```cpp
void SD_Card::write_to_SDcard(...) {
    if (timing_condition) {
        File file = SD.open(...);
        // ... write data ...
    }  // file goes out of scope here - auto-closed on Arduino
    file.close();  // BUG: 'file' is not in scope here!
}
```

### ⚠️ Risks

| Issue | Severity | Why It Matters |
|-------|----------|----------------|
| **SD card wear** | Low-Medium | Writing every 5 seconds = 17,280 writes/day. SD cards have limited write cycles. |
| **No file write error handling** | Medium | If SD card fills up or is removed, no recovery mechanism. |

### 💡 Improvements

1. **Fix file scope issue** - move `file.close()` inside the if-block
2. **Write header per file, not per boot:**
```cpp
File file = SD.open(filename, FILE_READ);
bool fileExists = (file.size() > 0);
file.close();

file = SD.open(filename, FILE_WRITE);
if (!fileExists) {
    file.println(data_names);
}
```

---

## clock_rtc.cpp

### 🐛 Bugs

| Issue | Line | Explanation |
|-------|------|-------------|
| **Misplaced closing brace** | 257 | In `adjust_second(Ds1302*)`, the `setDateTime` call is inside the if-block instead of after it. |

```cpp
// Current (WRONG):
if (second > 59) {
    second = 0;
    Ds1302::DateTime newTime = {...};  // Only runs when second wraps!
    rtc->setDateTime(&newTime);
}
}

// Should be:
if (second > 59) {
    second = 0;
}
Ds1302::DateTime newTime = {...};
rtc->setDateTime(&newTime);
}
```

### ⚠️ Risks

| Issue | Severity | Why It Matters |
|-------|----------|----------------|
| **No calendar validation** | Low | Setting day to 31 is allowed for February, etc. Not critical for a plant system. |
| **Year rollover hardcoded** | Low | Year wraps from 75→25 (DS1302) or 2075→2025. Arbitrary but functional. |

---

## buttons.cpp

### 🐛 Bugs

| Issue | Severity | Explanation |
|-------|----------|-------------|
| **Blocking `delay(100)` in button handlers** | Medium | Each button press blocks for 100ms. Combined with calibration, this adds latency. |
| **Inconsistent `lit` state management** | Low | `lit` is set true at start of `select_button()`, then potentially set false in HOME case, causing flickering logic. |

### 💡 Improvements

1. Replace `delay(100)` with timestamp-based debounce already done in ISR
2. Consider state machine pattern for cleaner edit mode transitions

---

## screen.cpp

### 🐛 Bugs

| Issue | Line | Explanation |
|-------|------|-------------|
| **Blocking `delay(2000)` in `innit()` and STARTUP** | 21, 346 | 4 seconds of blocking during initialization. |
| **`select_char` undefined** | 20 | `lcd->createChar(0, select_char);` references undeclared variable. |

### ⚠️ Risks

| Issue | Severity | Why It Matters |
|-------|----------|----------------|
| **RAM usage from String class** | Low | No `String` class used ✓ - good practice! |
| **No `PROGMEM` for static strings** | Low | Several strings could be moved to flash to save RAM. |

### 💡 Improvements

1. Use `F()` macro consistently (partially done):
```cpp
// Already good:
lcd->print(F("Instagram"));
// Could improve:
lcd->print("calibrate dry");  // Move to F()
```

---

## plant.h / screen.h

### 💡 Improvements

1. Include guards already present ✓
2. **Make timing constants `const` or `constexpr`:**
```cpp
// In plant.h:
static constexpr unsigned long MIN_WATER_INTERVAL = 20000;
```
3. Consider using `uint8_t` for pins to clearly indicate single-byte storage

---

## Summary of Critical Fixes Needed

| Priority | File | Issue | Status |
|----------|------|-------|--------|
| 🔴 Critical | sd_card.cpp | `file.close()` scope error | ✅ Fixed |
| 🔴 Critical | sd_card.cpp | CSV header not written per file | ✅ Fixed |
| 🔴 Critical | sd_card.cpp | Missing newline after data rows | ✅ Fixed |
| 🔴 Critical | clock_rtc.cpp | Misplaced brace in `adjust_second` | ✅ Fixed |
| 🟠 High | plant.cpp | No pump timeout safety | ✅ Fixed |
| 🟠 High | main.cpp | No button debounce | ✅ Fixed |
| 🟡 Medium | main.cpp | millis() overflow pattern | ✅ Fixed |
| 🟡 Medium | plant.cpp | millis() overflow in calibration | ✅ Fixed |
| 🟡 Medium | plant.cpp | No sensor disconnect detection | ✅ Fixed |
| 🟢 Low | sd_card.cpp | Unreachable code in write_to_pc | ✅ Fixed |
| 🟢 Low | sd_card.cpp | Removed debug "test" print | ✅ Fixed |

---

## Future Recommendations

1. **Add watchdog timer** for automatic recovery from hangs
2. **Implement non-blocking watering** using state machine
3. **Add daily watering limits** to prevent flooding
4. **Consider EEPROM storage** for calibration values (with wear leveling)
5. **Add error LED** or buzzer for critical failures
