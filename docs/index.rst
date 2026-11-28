ds1307
======

Driver for the DS1307 serial real-time clock: BCD time and date registers,
56 bytes of battery-backed RAM and a programmable square-wave output, all over
plain I2C. The chip answers on the fixed address ``0x68`` and is a 5 V part
(4.5-5.5 V in the datasheet); the backup cell on VBAT keeps the oscillator and
the RAM alive while the main supply is off. The bus runs at 100 kHz, the
DS1307 is a standard-mode device.

``ds1307_init_desc()`` only fills the descriptor and creates the mutex, the bus
is set up on the first transfer. ``ds1307_set_time()`` leaves the clock
running: the halt bit of the seconds register goes out as zero in the same
frame. ``ds1307_start()`` stops or starts the oscillator,
``ds1307_is_running()`` reports the halt bit.

The chip stores BCD. ``ds1307_get_time()`` converts to ``struct tm`` and
``ds1307_set_time()`` back; out-of-range fields are rejected with
``ESP_ERR_INVALID_ARG``: seconds and minutes 0-59, hours 0-23, weekday 0-6 with
Sunday as 0, day 1-31, month 0-11, year 100-199 (2000-2099). There is no
century register. Reading in 12-hour mode is supported, 12 AM becomes 0:00;
writing always uses 24-hour mode. A chip without a working backup cell answers
with ``0xFF`` or with invalid BCD digits, and ``ds1307_get_time()`` rejects
such a frame with ``ESP_ERR_INVALID_RESPONSE``.

The DS1307 latches nothing on read, so the seven registers are read
sequentially and a carry in the middle of the transfer can mix the old and the
new second; the window is one bus transaction long.

The SQW/OUT pin can output a square wave or a static level through the control
register at ``0x07``: ``ds1307_enable_squarewave()`` toggles SQWE,
``ds1307_set_squarewave_freq()`` selects 1 Hz, 4.096 kHz, 8.192 kHz or
32.768 kHz and keeps the other bits, ``ds1307_set_output()`` sets the level
driven on the pin when the square wave is off. The pin is open-drain and needs
a pull-up; the driver does not configure the GPIO.

56 bytes at ``0x08``-``0x3F`` survive power loss with the
backup cell. The RAM functions take an offset into that window and a length,
reject a range that leaves it, and move a multi-byte range in one I2C
transaction.

.. doxygenfile:: ds1307.h
