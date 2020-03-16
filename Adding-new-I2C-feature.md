# Basic
* Seesaw uses a 2 byte register scheme ([more info](https://learn.adafruit.com/adafruit-seesaw-atsamd09-breakout/reading-and-writing-data))
  * First byte (`highByte`) = base register address (ex, 0x0E = NeoPixel)
  * Second byte (`lowByte`) = function register address (ex, 0x01 = NeoPixel output pin)
* List of base registers
  * `0x00` - status
  * `0x01` - GPIO
  * `0x02`-`0x07` - sercom
  * `0x08` - timer
  * `0x09` - ADC
  * `0x0A` - DAC
  * `0x0B` - interrupts
  * `0x0C` - DAP
  * `0x0D` - EEPROM
  * `0x0E` - NeoPixel
  * `0x0F` - touch
  * `0x10` - keypad
  * `0x11` - encoder
* Routing is done in `Delegate.cpp` with nested switch statements
  * see `Delegate::Started()`
* Constants are defined in `RegisterMap.h`

# Add new register
* Summary of files modified:
  * `Makefile`
  * `include/RegisterMap.h`
  * `include/event.h`
  * `include/hsm_id.h`
  * `source/Delegate.cpp`
  * `source/System.cpp`
  * `source/event.cpp`
  * `source/main.cpp`
  * `include/Foo.h`
  * `source/Foo.cpp`
* Add to enums in `hsm_id.h` for id and priority
* Create new read/write event classes and add to `event.h`
  * Derive from `Evt`
  * read = `FooReadRegReq(uint8_t requesterId, uint8_t reg, Fifo *dest)`
  * write = `FooWriteRegReq(uint8_t reg, int32_t value)`
* Add call to start evt in `System.cpp`
  * Look in `System::Starting()`
* Add to enums in `event.h` and `event.cpp`
  * ?? event ids in .h, event name in .cpp ??
* Create new `#define`s in `RegisterMap.h`
  * base register value = `SEESAW_FOO_BASE`
  * function register value(s) = `SEESAW_FOO_SOMEFUNC`
* Add to switch in `Delegate.cpp`, see `case DELEGATE_PROCESS_COMMAND:{` clause
  * Basic action is to create and broadcast a new event (`Evt`)
```cpp
case SEESAW_FOO_BASE:{
  Evt *evt = new FooReadRegReq(req.getRequesterId(), lowByte, req.getFifo());
  QF::PUBLISH(evt, me);
  break;
}
```
* Create `Foo.h` and `Foo.cpp` to define class
  * Derive from `QActive`
  * add new file to Makefile
* Create instances in `main.cpp` and call `.Start()`