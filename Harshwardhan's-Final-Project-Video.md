# Overview

This page provides an overview of Harshwardhan's contribution to the AESD Final Project "Busbar Monitoring System"

# Video Outline
See [Project Video](https://drive.google.com/drive/folders/1VZ31vE2IumHZspa062ijduVHY-mTmI4x?usp=sharing) here

The video demonstrates:
* Buildroot environment setup at the client-side (including WiFi and SSH).
* Interfacing the MLX90614 contactless temperature sensor over an I2C communication protocol.
* Establishing the communication between server and client to transfer the data fetched by MLX90614.
* Integrating HTU21D (humidity) and MLX90614 (temperature) sensors on the same I2C bus.
* Transmitting the data from both the sensors simultaneously over socket communication (server to client).

## Challenges
My most difficult challenge when implementing this project were:
* Interfaced the temperature sensor (MLX90614) by exploring various resources such as the datasheet to understand the working of the sensor and the procedure to fetch the data from it.
* Explored the working of `linux/i2c-dev.h` and `linux/i2c.h` libraries to make use of these while writing the user-space I2C driver that reads from and writes to the temperature sensor (using C programming).
* Figured out how to avoid the truncation of data when transmitted from the server to the client.

## Lessons Learned
The most important topics I learned from this project were:
* Learned more about the buildroot environment.
* Learned the WiFi setup and SSH configuration.
* Understood the working of the I2C protocol while interfacing the sensor with the Raspberry Pi 3 B+.
* Learned more about `socket()`, `bind()`, `listen()`, `accept()` and `connect()` functions in socket programming while establishing the communication between the server and the client.