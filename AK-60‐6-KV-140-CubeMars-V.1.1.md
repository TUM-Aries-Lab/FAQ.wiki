
<details>
<summary>Motor stops randomly</summary>

For me it helped to update the Cubemars Firmware to the version V.2.

Motor Manual: https://www.cubemars.com/images/file/20241217/1734428582786471.pdf

Files can be found:
- [hex.file](https://github.com/TUM-Aries-Lab/FAQ/blob/main/AK60-6_140kv_HV2.2_FV1.1_BOOT%2BSERVOAPP%2BMITAPP_20240119.hex)
- [MIT App.bin](https://github.com/TUM-Aries-Lab/FAQ/blob/main/CMESC_MIT_APP_AK60_6_KV140_20240118.bin)
- [Servo App.bin](https://github.com/TUM-Aries-Lab/FAQ/blob/main/CMESC_SERVO_APP_AK60_6_140_20240118.bin)

</details>

<details>
<summary>Loud motor noise & low torque values</summary>
The motor gives out torque values which are extremely low (almost around 0) and the motor becomes loud when adding a lot to it while its running.

Possible Solution: Check in the CubeMarstool under debug, if all the motor settings are set correctly, especially the set_can_time_out value should be set to 0.
![WhatsApp Image 2026-04-14 at 18 46 48](https://github.com/user-attachments/assets/d9257057-3e8a-436c-938e-bf4581979371)

</details>

<details>
<summary>Motor shows only constant values for Torque, Position and Velocity when reading out the raw Message (in Simulink) </summary>

For me it helped to update the Cubemars Firmware to the version V.2.

Motor Manual: https://www.cubemars.com/images/file/20241217/1734428582786471.pdf

Files can be found:
- [hex.file](https://github.com/TUM-Aries-Lab/FAQ/blob/main/AK60-6_140kv_HV2.2_FV1.1_BOOT%2BSERVOAPP%2BMITAPP_20240119.hex)
- [MIT App.bin](https://github.com/TUM-Aries-Lab/FAQ/blob/main/CMESC_MIT_APP_AK60_6_KV140_20240118.bin)
- [Servo App.bin](https://github.com/TUM-Aries-Lab/FAQ/blob/main/CMESC_SERVO_APP_AK60_6_140_20240118.bin)

</details>
