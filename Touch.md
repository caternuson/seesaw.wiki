* Base Register Address (`high_byte`) = `0x0F`
* Function Register Address (`low_byte`) = passed directly on via event
```cpp
Evt *evt = new TouchReadRegReq(req.getRequesterId(), lowByte, req.getFifo());
QF::PUBLISH(evt, me);
```
* Signal name for `TouchReadRegReq` is `TOUCH_READ_REG_REQ`
  * The `AOTouch` active object is the only subscriber
  * `lowByte` is passed in as `reg` to the `TouchReadRegReq` event class ctor
  * `TouchReadRegReq::getReg()` is used to return it
* in `AOTouch` the `lowByte`/`reg` value is used to determine touch channel
```cpp
    #define SEESAW_TOUCH_CHANNEL_0 0x10
    #define SEESAW_TOUCH_CHANNEL_1 0x11
    #define SEESAW_TOUCH_CHANNEL_2 0x12
    #define SEESAW_TOUCH_CHANNEL_3 0x13
```
* `touch_measure()` is called
  * defined in `adafruit_ptc.cpp`
  * passes in a `adafruit_ptc_config` struct 
```cpp
    adafruit_ptc_get_config_default(&config0);
    config0.pin = CONFIG_TOUCH0_PIN;

    _GET_Y_LINE(config0.pin,config0.yline)
    config0.oversample = f;
    config0.seriesres = r;
    config0.freqhop = fh;
```


