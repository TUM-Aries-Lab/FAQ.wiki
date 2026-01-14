Welcome to the FAQ wiki!

# Frequently Asked Questions

## BNO055 IMU
<details>
<summary>All Issues</summary>

<details>
<summary><a href="https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/faqs#faq-2974424" target="_blank">I'm sometimes losing data over I2C, what can I do about this?</a></summary>
"Depending on your system setup, you might need to adjust the pullups on the SCL and SDA lines to be a bit stronger. The BNO055 has very tight timing requirements on the I2C bus, requiring short setup and rise times on the signals. By default the breakout board has 10K pullups, which might be too weak on some setups. You can shorten the rise times and extend the setup time on the I2C lines with 'stronger' pullups. To do this simply add a 3.3K pullup on SCL and a 2.2K pullup on the SDA line with a breadboard or perma-proto board, which will override to weaker 10K pullups that are populated by default. See the image below for details:"
</details>

<details> <summary>Add Another</summary>
</details>

</details>

## Jetson Nano
<details> <summary>All Issues</summary>
</details>

## LiPo Batteries
<details> <summary>All Issues</summary>
</details>
