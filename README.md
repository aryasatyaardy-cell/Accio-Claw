# Accio Claw
A claw mechanism that use extended claw mechanism that can be used for grabbing stuff

<img width="726" height="685" alt="image" src="https://github.com/user-attachments/assets/832348ae-0c5f-41c0-b6ea-f5d90278dc14" />

With MG90S servo

<img width="726" height="685" alt="image" src="https://github.com/user-attachments/assets/6125a914-cf5c-4fe6-9eca-ace093132034" />

Without MG90S servo

## Part used
For the claw it self, it use 3 180° servo, 2 for the limbs/link and one for the claw itself

You can use any micro controller such as ESP32, ARDUINO UNO, Raserry Pi, etc to controll the servos, but I reccomend using PCA9685 as servo driver because it reduce the connection to you microcontroller down to 2 GPIO because it communicate with SDA and SCL only

## Wiring structure
If you use PCA9685 (but honestly, why, cus this only need 2 servos)
1. Connect servos to PCA9685
2. Connect PCA9685 to microcontroller (SDA, SCL, 3.3v and GND)
3. Connect 5v-6v power supply to PCA9685 to power the servo

And you're done!

*PS: It'seasier to use 180° servo as you can set the degree accurately but it's up to u cus 360° servo is more flexible

## Hyperlinks
*  [BOM.csv](https://github.com/aryasatyaardy-cell/Accio-Claw/blob/main/BOM.csv)
*  [PrintFiles.STEP](https://github.com/aryasatyaardy-cell/Accio-Claw/tree/main/Burger%20claw)







## Devlog

Added extension to the back, the last linkage is near, I just need to 3D print it after

<img width="1104" height="582" alt="image" src="https://github.com/user-attachments/assets/da4df685-4a30-4e2c-b14b-1fd81bc74a68" />

Finished the bottom part

<img width="626" height="611" alt="image" src="https://github.com/user-attachments/assets/78a1bf68-fee5-4cdb-8686-6dd2e85d98b2" />

Ok, a lil upgrade, this took an hour dawg

<img width="584" height="368" alt="image" src="https://github.com/user-attachments/assets/637e333e-2aed-498f-954f-f2d5a08be63b" />


First go at 4 claw mechanism

<img width="539" height="456" alt="image" src="https://github.com/user-attachments/assets/1ba333d5-b214-4af8-8de0-dbb5ce8e6a55" />

Adding a Y axis servo at the back

<img width="637" height="667" alt="image" src="https://github.com/user-attachments/assets/18280f90-e097-4dc8-b97d-7528a192d2a1" />
<img width="1043" height="949" alt="image" src="https://github.com/user-attachments/assets/5ad17a35-c17e-40a9-9024-418d8919e5f0" />

Made the gears
<img width="911" height="796" alt="image" src="https://github.com/user-attachments/assets/8a554dff-6cdb-471c-8294-dec464cc8f99" />
