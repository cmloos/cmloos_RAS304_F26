---
layout: default
title: Dual-Motor PID Controller
---

# Dual-Motor PID Controller

A microcontroller program that runs two independent PID loops. A PC sends target angles for each motor over USB, the motor positions arrive over a second UART, and the controller sends back a drive value for each motor.

<!-- Add a photo, GIF, or video of the project here, for example: -->
<!-- ![Demo](assets/demo.gif) -->

## How it fits together

| Piece | File | Role |
|-------|------|------|
| Entry point | `main.c` | Initializes the system and PID controllers, then polls both UARTs forever |
| Controller | `pid_system.c` | Parses packets, runs the PID math, sends drive values back |
| PC test tool | `TestProgram.py` | Sends target angles over USB serial and prints the feedback |

**Data flow**

1. `TestProgram.py` sends a setpoint packet over USB (UART2, USB CDC).
2. An external sender reports the motor positions on UART4.
3. For each position packet, the PID runs for both motors and the drive values go back out on UART4.

---

## 1. `main.c`

The main loop does no work itself. It calls two handlers that each drain their UART and act on any complete packet.

```c
#include "mcc_generated_files/system/system.h"
#include "pid_system.h"
/*
    Main application
*/

int main(void)
{
    SYSTEM_Initialize();
    PID_Init();
    while(1)
    {
        PID_ProcessSetpoints(); // Handle USB CDC data for target angles/setpoints
        PID_ProcessUART();      // Handle UART4 data for motor positions and drive outputs
    }    
}
```

---

## 2. `pid_system.c`

This file holds the PID controllers and both packet parsers.

**Packet formats** (all values little-endian, 12-bit range 0–4095):

| Direction | Format |
|-----------|--------|
| Setpoints in (UART2) | `[0xA5][sp1_L][sp1_H][sp2_L][sp2_H][0x5A]` |
| Positions in (UART4) | `[0xAA][pos1_L][pos1_H][pos2_L][pos2_H][0x55]` |
| Drive out (UART4) | `[0xAA][drive1][drive2][0x55]` (each drive is 0–255) |

Incoming values are normalized to 0.0–1.0 by dividing by 4095, and each PID output is clamped to the same 0.0–1.0 range.

```c
#include "pid_system.h"
#include <stdint.h>
#include <stdbool.h>
#include "mcc_generated_files/uart/uart2.h" // USB CDC mapped UART
#include "mcc_generated_files/uart/uart4.h" // Motor position UART

// --- PID Structure and Parameters --- //
typedef struct {
    double kp, ki, kd;
    double setpoint;
    double last_error;
    double integral;
    double output;
} PID_t;

static PID_t pid_motor1 = { .kp = 1.0, .ki = 0, .kd = 0, .setpoint = 0 };
static PID_t pid_motor2 = { .kp = 1.0, .ki = 0, .kd = 0, .setpoint = 0 };

#define PKT_START_POS 0xAA
#define PKT_END_POS   0x55
#define PKT_START_SP  0xA5
#define PKT_END_SP    0x5A

static uint8_t posRxBuffer[10];
static uint8_t posRxIndex = 0;
static uint8_t spRxBuffer[10];
static uint8_t spRxIndex = 0;

// --- PID Update Logic --- //
static double PID_Update(PID_t *pid, double measurement) {
    double error = pid->setpoint - measurement;
    pid->integral += error;
    double derivative = error - pid->last_error;
    pid->output = pid->kp * error + pid->ki * pid->integral + pid->kd * derivative;
    pid->last_error = error;
    if(pid->output < 0) pid->output = 0;
    if(pid->output > 1.0) pid->output = 1.0;
    return pid->output;
}

void PID_Init(void) {
    pid_motor1.kp = 1.0; pid_motor1.ki = 0; pid_motor1.kd = 0;
    pid_motor2.kp = 1.0; pid_motor2.ki = 0; pid_motor2.kd = 0;
    pid_motor1.last_error = pid_motor2.last_error = 0;
    pid_motor1.integral = pid_motor2.integral = 0;
    pid_motor1.setpoint = 0.5;
    pid_motor2.setpoint = 0.5;
}

// --- Process Setpoints from UART2 (USB CDC) --- //
// Format: [0xA5][sp1_L][sp1_H][sp2_L][sp2_H][0x5A]
void PID_ProcessSetpoints(void) {
    while (UART2_IsRxReady()) {
        uint8_t byte = UART2_Read();
        if (spRxIndex == 0 && byte != PKT_START_SP) continue;
        spRxBuffer[spRxIndex++] = byte;
        if (spRxIndex == 6) {
            if (spRxBuffer[0] == PKT_START_SP && spRxBuffer[5] == PKT_END_SP) {
                uint16_t sp1 = spRxBuffer[1] | (spRxBuffer[2] << 8);
                uint16_t sp2 = spRxBuffer[3] | (spRxBuffer[4] << 8);
                // Normalize to 0.0–1.0 (assume 0-4095 for full range, or use your own scale)
                pid_motor1.setpoint = sp1 / 4095.0;
                pid_motor2.setpoint = sp2 / 4095.0;
            }
            spRxIndex = 0;
        }
    }
}

// --- Process Positions from UART4 (external sender) --- //
// Format: [0xAA][pos1_L][pos1_H][pos2_L][pos2_H][0x55]
void PID_ProcessUART(void) {
    while(UART4_IsRxReady()) {
        uint8_t byte = UART4_Read();
        if(posRxIndex == 0 && byte != PKT_START_POS) continue;
        posRxBuffer[posRxIndex++] = byte;
        if(posRxIndex == 6) {
            if(posRxBuffer[0] == PKT_START_POS && posRxBuffer[5] == PKT_END_POS) {
                uint16_t pos1 = posRxBuffer[1] | (posRxBuffer[2] << 8);
                uint16_t pos2 = posRxBuffer[3] | (posRxBuffer[4] << 8);
                double norm_pos1 = pos1 / 4095.0;
                double norm_pos2 = pos2 / 4095.0;
                double drive1 = PID_Update(&pid_motor1, norm_pos1);
                double drive2 = PID_Update(&pid_motor2, norm_pos2);
                // Optionally transmit drives over UART4 as feedback, or use your own transport
                if (UART4_IsTxReady()) {
                    UART4_Write(PKT_START_POS);
                    UART4_Write((uint8_t)(drive1 * 255));
                    UART4_Write((uint8_t)(drive2 * 255));
                    UART4_Write(PKT_END_POS);
                }
            }
            posRxIndex = 0;
        }
    }
}
```

---

## 3. `TestProgram.py`

A small PC-side script that uses [pyserial](https://pyserial.readthedocs.io). It asks for a target angle for each motor, converts the angles to 12-bit values, sends the setpoint packet, then listens for one second and prints the drive values that come back.

Change `PORT` to match your device (for example `COM5` on Windows or `/dev/ttyACM0` on Linux).

```python
import serial
import struct
import time

# ----- Settings -----
PORT = 'COM3'  # Change this to your CDC port (e.g., COM5, /dev/ttyACM0)
BAUD = 115200  # Match baud rate as set in MCC
TIMEOUT = 0.2  # Serial read timeout in seconds


def angle_to_raw(angle):
    """Convert a 0-360 degree angle to 0-4095 (12-bit)"""
    return int((4095 * angle) / 360) & 0xFFF


def build_setpoint_packet(angle1_deg, angle2_deg):
    raw1 = angle_to_raw(angle1_deg)
    raw2 = angle_to_raw(angle2_deg)
    pkt = struct.pack('<BHHB', 0xA5, raw1, raw2, 0x5A)
    return pkt


def parse_feedback(response):
    if len(response) == 4 and response[0] == 0xAA and response[3] == 0x55:
        drive1 = response[1] / 255.0
        drive2 = response[2] / 255.0
        print(f'Drive1: {drive1:.2f}, Drive2: {drive2:.2f}')
    else:
        print(f'Bad feedback packet: {response.hex()}')


def main():
    with serial.Serial(PORT, BAUD, timeout=TIMEOUT) as ser:
        print(f'Opened serial port {PORT}')

        angle1 = float(input('Enter target angle for Motor 1 (0–360): '))
        angle2 = float(input('Enter target angle for Motor 2 (0–360): '))

        pkt = build_setpoint_packet(angle1, angle2)
        print(f'Sending setpoint packet: {pkt.hex()}')
        ser.write(pkt)

        # Try to read feedback for a short period
        start = time.time()
        while time.time() - start < 1.0:
            resp = ser.read(4)
            if resp:
                parse_feedback(resp)
            time.sleep(0.05)


if __name__ == '__main__':
    main()
```
