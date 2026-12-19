---
layout: post
comments: true
title: "BLE on Raspberry Pi Pico 2 W - from zero to hero"
categories: article
tags: [BLE, Raspberry Pi Pico 2 W, C, hardware]
excerpt_separator: <!--more-->
comments_id: 126

author:
- kyryl horbushko
- another world
- 🇺🇦 Ukraine 🇺🇦
---

Raspberry Pi Pico 2 W is a small and cheap board with a radio on it, so it can talk to a phone without any additional modules. But between "the board supports Bluetooth" and "I see my data on the phone" there are a few configuration files, and they are not obvious at all.
<!--more-->

In this article, we will set up BLE on the Pico 2 W from zero, with C and the official Pico SDK. The goal is the smallest firmware that does all the main things:

- it can be found by a phone
- it accepts a connection
- it receives a command - turns the LED on and off
- it sends data back - a new value every second

No Wi-Fi, no pairing, no RTOS - just BLE and about 100 lines of code.

The plan:

1. **Components and tools**
2. **BLE in 2 minutes**
3. **Firmware, step by step**
4. **Build and flash**
5. **Test with a phone**
6. **What to check if it doesn't work**
7. **Pitfalls**

## Components and tools

**Hardware:**

* Raspberry Pi Pico 2 W
* USB cable - with data lines, not only for charging
* A phone with BLE

> The letter **W** is important. The regular Pico 2 looks almost the same, but it doesn't have a radio at all.

**Soft:**

* [Pico SDK](https://github.com/raspberrypi/pico-sdk) - I use 2.3.0
* ARM GCC toolchain, CMake and Python 3 (the SDK uses Python to process the description of our service)
* [nRF Connect](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-mobile) or [LightBlue](https://punchthrough.com/lightblue/) on the phone

If u don't have the SDK yet, the simplest way is the official **Raspberry Pi Pico** extension for VS Code, it downloads everything. If u prefer to do it manually, don't forget about submodules - both the Bluetooth stack and the radio driver live there:

{% highlight sh %}
git clone https://github.com/raspberrypi/pico-sdk.git
cd pico-sdk
# btstack, cyw43-driver, tinyusb and others
git submodule update --init
# cmake will look for this variable
export PICO_SDK_PATH=$PWD
{% endhighlight %}

## BLE in 2 minutes

Only the terms that we really need:

| Term | Meaning |
|---|---|
| Peripheral | the device that offers data - our Pico |
| Central | the device that searches and connects - the phone |
| Advertising | short packets "I'm here", sent by the peripheral |
| GATT | the rules of how data is organized |
| Service | a group of values, like a class |
| Characteristic | one value, like a property of this class |
| Notify | the peripheral sends a new value by itself, without a request |

Our device will have one service with 2 characteristics, one for each direction:

<div style="text-align:center">
<a href="{{site.baseurl}}/assets/posts/images/2026-12-20-ble-on-raspberry-pi-pico-2-w/gatt.svg">
<img src="{{site.baseurl}}/assets/posts/images/2026-12-20-ble-on-raspberry-pi-pico-2-w/gatt.svg" alt="phone, service and 2 characteristics" width="650"/>
</a>
</div>
<br>
<br>

* **LED** - the phone writes 1 or 0, and the LED on the board turns on or off
* **Counter** - the Pico sends a new number every second. Later u can replace it with a real sensor

On the Pico side there are 2 pieces of software: the `cyw43` driver that talks to the radio chip, and [BTstack](https://github.com/bluekitchen/btstack) - the Bluetooth stack itself. Both are part of the SDK.

## Firmware, step by step

> Snippets below have comments that explain each line. The complete file, without them, is in step 10.

### Step 1 - Create the project

We need 5 files:

{% highlight text %}
pico_ble
├── CMakeLists.txt          how to build
├── pico_sdk_import.cmake   how to find the SDK
├── btstack_config.h        settings of the Bluetooth stack
├── pico_ble.gatt           description of our service
└── main.c                  the code
{% endhighlight %}

`pico_sdk_import.cmake` is not ours, just copy it from the SDK:

{% highlight sh %}
cp $PICO_SDK_PATH/external/pico_sdk_import.cmake .
{% endhighlight %}

### Step 2 - Configure the build

`CMakeLists.txt`:

{% highlight cmake %}
cmake_minimum_required(VERSION 3.13)

# the board with the radio
set(PICO_BOARD pico2_w CACHE STRING "Board type")

# must be before project()
include(pico_sdk_import.cmake)

project(pico_ble C CXX ASM)
set(CMAKE_C_STANDARD 11)

pico_sdk_init()

add_executable(pico_ble main.c)

# btstack_config.h is searched here
target_include_directories(pico_ble PRIVATE ${CMAKE_CURRENT_LIST_DIR})

target_link_libraries(pico_ble
    pico_stdlib
    pico_cyw43_arch_none
    pico_btstack_ble
    pico_btstack_cyw43
)

# pico_ble.gatt -> pico_ble.h
pico_btstack_make_gatt_header(pico_ble PRIVATE ${CMAKE_CURRENT_LIST_DIR}/pico_ble.gatt)

# printf goes to USB
pico_enable_stdio_usb(pico_ble 1)
pico_enable_stdio_uart(pico_ble 0)

# creates pico_ble.uf2
pico_add_extra_outputs(pico_ble)
{% endhighlight %}

Four things are important here:

- `PICO_BOARD` - it should be `pico2_w`. With `pico2` the SDK doesn't know about the radio, and the Bluetooth libraries won't be available.
- `pico_btstack_ble` is the stack, and `pico_btstack_cyw43` connects it to the radio chip. We need both.
- `pico_cyw43_arch_none` - "none" means no network stack (we don't use Wi-Fi). The radio is served in the background, from interrupts.
- `pico_btstack_make_gatt_header` takes our `.gatt` file and makes a C header from it. More about it in step 4.

### Step 3 - Configure BTstack

BTstack doesn't have default settings. It looks for a file with the name `btstack_config.h`, and if something is missing - the build fails. This is the place where most of the people stop, so let's split it into groups.

**Role and logs.** We are a peripheral only, so the central part is not compiled at all:

{% highlight c %}
#define ENABLE_LE_PERIPHERAL
#define ENABLE_LOG_ERROR
#define ENABLE_PRINTF_HEXDUMP
{% endhighlight %}

**Platform.** What the SDK gives to the stack: time in milliseconds and `assert`. AES is calculated by software:

{% highlight c %}
#define HAVE_EMBEDDED_TIME_MS
#define HAVE_ASSERT
#define ENABLE_SOFTWARE_AES128
{% endhighlight %}

**Buffers.** The driver adds its own 4 bytes before each packet and wants packets aligned to 4 bytes. With other values it simply doesn't compile:

{% highlight c %}
#define HCI_OUTGOING_PRE_BUFFER_SIZE 4
#define HCI_ACL_CHUNK_SIZE_ALIGNMENT 4
// the biggest packet
#define HCI_ACL_PAYLOAD_SIZE (255 + 4)
{% endhighlight %}

**Flow control.** Bluetooth and Wi-Fi share one bus to the chip. These limits don't allow the stack to overrun it, I took them from the SDK as is:

{% highlight c %}
#define MAX_NR_CONTROLLER_ACL_BUFFERS 3
#define MAX_NR_CONTROLLER_SCO_PACKETS 3
#define ENABLE_HCI_CONTROLLER_TO_HOST_FLOW_CONTROL
#define HCI_HOST_ACL_PACKET_LEN 1024
#define HCI_HOST_ACL_PACKET_NUM 3
#define HCI_HOST_SCO_PACKET_LEN 120
#define HCI_HOST_SCO_PACKET_NUM 3
{% endhighlight %}

**Limits.** There is no `malloc` here, all the memory is reserved during the build. So we say how many objects of each type we need:

{% highlight c %}
// one phone at a time
#define MAX_NR_HCI_CONNECTIONS 1
#define MAX_NR_L2CAP_CHANNELS 2
#define MAX_NR_L2CAP_SERVICES 2
// we are a server, not a client
#define MAX_NR_GATT_CLIENTS 0
#define MAX_NR_SM_LOOKUP_ENTRIES 3
#define MAX_NR_WHITELIST_ENTRIES 1
// places for paired devices, not used in this example
#define MAX_NR_LE_DEVICE_DB_ENTRIES 4
#define NVM_NUM_DEVICE_DB_ENTRIES 4
// for a database created at runtime; ours is static, but the build asks for it
#define MAX_ATT_DB_SIZE 512
{% endhighlight %}

All groups go into one file, inside of a usual `#ifndef` guard. After this, u can copy it from project to project almost without changes.

### Step 4 - Describe the service

Now the interesting part - `pico_ble.gatt`:

{% highlight text %}
PRIMARY_SERVICE, GAP_SERVICE
CHARACTERISTIC, GAP_DEVICE_NAME, READ, "Pico BLE"

// Our service
PRIMARY_SERVICE, B9874E0C-B0E9-4F41-B527-6F2D4171189B
// LED
CHARACTERISTIC, B9874E0D-B0E9-4F41-B527-6F2D4171189B, READ | WRITE | DYNAMIC,
// Counter
CHARACTERISTIC, B9874E0E-B0E9-4F41-B527-6F2D4171189B, READ | NOTIFY | DYNAMIC,
{% endhighlight %}

The format is simple: type, UUID, properties, value.

- `GAP_SERVICE` with a name is a standard service, every device should have it. The value is constant, so BTstack answers by itself.
- `DYNAMIC` means "ask my code for the value".
- `NOTIFY` also adds a hidden descriptor, where the phone writes "I want to receive updates". U will see it in the code as `CLIENT_CONFIGURATION`.

UUIDs should be your own. Generate one and change a digit for each characteristic:

{% highlight sh %}
uuidgen
{% endhighlight %}

> Short 16-bit UUIDs, like `180F` for a battery, are reserved by Bluetooth SIG. Use them only for standard services.

During the build this file becomes `pico_ble.h`, with the database in `profile_data` and a constant for each value. The names are long, so I made short ones at the top of `main.c`:

{% highlight c %}
#define LED_VALUE      ATT_CHARACTERISTIC_B9874E0D_B0E9_4F41_B527_6F2D4171189B_01_VALUE_HANDLE
#define COUNTER_VALUE  ATT_CHARACTERISTIC_B9874E0E_B0E9_4F41_B527_6F2D4171189B_01_VALUE_HANDLE
// the hidden descriptor, created by NOTIFY
#define COUNTER_CONFIG ATT_CHARACTERISTIC_B9874E0E_B0E9_4F41_B527_6F2D4171189B_01_CLIENT_CONFIGURATION_HANDLE
{% endhighlight %}

A **handle** is just a number of a value inside the database. The phone and the stack use handles instead of UUIDs, because they are much shorter.

### Step 5 - Start the stack

The whole `main`:

{% highlight c %}
int main(void) {
    // printf over USB
    stdio_init_all();
    // start the radio chip, this also prepares BTstack
    if (cyw43_arch_init()) return 1;

    // L2CAP - the layer that carries packets
    l2cap_init();
    // SM - security manager, the GATT server depends on it
    sm_init();
    // our database + functions for read and write
    att_server_init(profile_data, on_read, on_write);
    // connected, disconnected, can send
    att_server_register_packet_handler(on_event);

    start_advertising();

    // call on_timer in a second
    timer.process = on_timer;
    btstack_run_loop_set_timer(&timer, PERIOD_MS);
    btstack_run_loop_add_timer(&timer);

    // turn on Bluetooth
    hci_power_control(HCI_POWER_ON);
    // never returns
    btstack_run_loop_execute();
}
{% endhighlight %}

The order is important: first layers from the bottom to the top, then our handlers, and the power at the very end. Everything before `HCI_POWER_ON` is only a preparation.

There is no `while (true)` with checks. If u know `RunLoop` from iOS, this is the same idea: we register callbacks, and the stack calls them when something happens.

### Step 6 - Advertise

To be visible, the Pico should say something about itself. One advertising packet is **31 bytes**, not more, and we fill it manually:

{% highlight c %}
static uint8_t adv_data[] = {
    // 2 bytes follow: type + flags (always visible, BLE only)
    2, BLUETOOTH_DATA_TYPE_FLAGS, 0x06,
    // 9 bytes follow: type + 8 letters
    9, BLUETOOTH_DATA_TYPE_COMPLETE_LOCAL_NAME, 'P', 'i', 'c', 'o', ' ', 'B', 'L', 'E',
    // 17 bytes follow: type + 16 bytes of the service UUID
    17, BLUETOOTH_DATA_TYPE_COMPLETE_LIST_OF_128_BIT_SERVICE_CLASS_UUIDS,
    // the UUID goes backwards, from the last byte to the first
    0x9B, 0x18, 0x71, 0x41, 0x2D, 0x6F, 0x27, 0xB5, 0x41, 0x4F, 0xE9, 0xB0, 0x0C, 0x4E, 0x87, 0xB9,
};
// the compiler will check the size for us
_Static_assert(sizeof(adv_data) <= 31, "advertising data is too long");
{% endhighlight %}

Each block is `length, type, data`, and the length includes the type but not itself. Let's count: 3 + 10 + 18 = 31. Exactly 31 - with this UUID, 8 letters is the maximum for the name.

> If u need a longer name, move it to the scan response - `gap_scan_response_set_data`. It's a second packet with 31 more bytes.

Why do we need the UUID here? An iOS app usually searches with `scanForPeripherals(withServices:)`, and it finds only devices that advertise this service. In the background it's the only option.

Now start it:

{% highlight c %}
static void start_advertising(void) {
    bd_addr_t no_address = {0};
    // 160 * 0.625 ms = 100 ms between packets (min and max)
    // 0 - anyone can connect; 0, no_address - not for one specific device
    // 0x07 - use all 3 advertising channels; 0 - no filter
    gap_advertisements_set_params(160, 160, 0, 0, no_address, 0x07, 0);
    gap_advertisements_set_data(sizeof(adv_data), adv_data);
    gap_advertisements_enable(1);
}
{% endhighlight %}

The interval is a balance: a short one - the phone finds the device faster, a long one - the battery lives longer.

### Step 7 - Read and write

When the phone reads a `DYNAMIC` value, BTstack calls us:

{% highlight c %}
static uint16_t on_read(hci_con_handle_t con, uint16_t handle, uint16_t offset, uint8_t *buffer, uint16_t size) {
    // which value does the phone want?
    switch (handle) {
        case LED_VALUE:
            // helper: puts 1 byte into the buffer
            return att_read_callback_handle_byte(led_on, offset, buffer, size);
        case COUNTER_VALUE:
            // the same for 4 bytes
            return att_read_callback_handle_little_endian_32(counter, offset, buffer, size);
        case COUNTER_CONFIG:
            // is the phone subscribed?
            return att_read_callback_handle_little_endian_16(notify_enabled, offset, buffer, size);
        default:
            return 0;
    }
}
{% endhighlight %}

The stack can call this function twice - first with an empty `buffer`, only to ask for the size, and then for the data. The `att_read_callback_handle_...` helpers know about this, so it's better to use them than to copy bytes manually.

Write is similar:

{% highlight c %}
static int on_write(hci_con_handle_t con, uint16_t handle, uint16_t mode, uint16_t offset, uint8_t *buffer, uint16_t size) {
    switch (handle) {
        case LED_VALUE:
            // never trust the size, anyone can send anything
            if (size != 1) return ATT_ERROR_INVALID_ATTRIBUTE_VALUE_LENGTH;
            led_on = buffer[0] != 0;
            // the LED is connected to the radio chip, not to the Pico
            cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, led_on);
            printf("LED: %d\n", led_on);
            break;
        case COUNTER_CONFIG:
            if (size != 2) return ATT_ERROR_INVALID_ATTRIBUTE_VALUE_LENGTH;
            // the phone subscribes or unsubscribes
            notify_enabled = little_endian_read_16(buffer, 0) == GATT_CLIENT_CHARACTERISTICS_CONFIGURATION_NOTIFICATION;
            printf("Notifications: %d\n", notify_enabled);
            break;
    }
    // 0 - everything is fine
    return 0;
}
{% endhighlight %}

A subscription is also a write, just to the hidden descriptor. That's what `setNotifyValue(true, for:)` does on iOS.

> On boards with W, `gpio_put(25, 1)` does nothing with the LED. It's controlled by the radio chip, so use `cyw43_arch_gpio_put`.

### Step 8 - Send notifications

Every second the timer changes the counter:

{% highlight c %}
static void on_timer(btstack_timer_source_t *ts) {
    // here can be your sensor
    counter++;
    // don't send now, ask for permission
    if (notify_enabled) att_server_request_can_send_now_event(connection);

    // the timer works only once, so start it again
    btstack_run_loop_set_timer(ts, PERIOD_MS);
    btstack_run_loop_add_timer(ts);
}
{% endhighlight %}

We can't send at any moment - the radio may be busy with a previous packet. So we ask, and the stack answers with `ATT_EVENT_CAN_SEND_NOW`. And there we send:

{% highlight c %}
        case ATT_EVENT_CAN_SEND_NOW: {
            uint8_t value[4];
            // number -> 4 bytes, the smallest first
            little_endian_store_32(value, 0, counter);
            att_server_notify(connection, COUNTER_VALUE, value, sizeof(value));
            break;
        }
{% endhighlight %}

> By default, one notification carries up to 20 bytes. Phones usually agree on more right after the connection, but don't count on it: `att_server_get_mtu(connection) - 3` gives u the real number.

### Step 9 - Connect and disconnect

The rest of the same `on_event` function:

{% highlight c %}
        case ATT_EVENT_CONNECTED:
            // remember who to talk to
            connection = att_event_connected_get_handle(packet);
            printf("Connected\n");
            break;
{% endhighlight %}

{% highlight c %}
        case ATT_EVENT_DISCONNECTED:
            // forget the phone and its subscription
            connection = HCI_CON_HANDLE_INVALID;
            notify_enabled = false;
            printf("Disconnected\n");
            break;
{% endhighlight %}

The reset of `notify_enabled` is easy to miss. Without it, the firmware will try to send data to a phone that left a long time ago. 

We don't need to start advertising again - BTstack stops it when the phone connects (we allowed only one connection), and continues after the disconnect.

### Step 10 - All together

The full `main.c`, a bit more than 100 lines:

{% highlight c %}
#include <stdio.h>
#include "pico/stdlib.h"
#include "pico/cyw43_arch.h"
#include "btstack.h"
#include "pico_ble.h"

#define LED_VALUE      ATT_CHARACTERISTIC_B9874E0D_B0E9_4F41_B527_6F2D4171189B_01_VALUE_HANDLE
#define COUNTER_VALUE  ATT_CHARACTERISTIC_B9874E0E_B0E9_4F41_B527_6F2D4171189B_01_VALUE_HANDLE
#define COUNTER_CONFIG ATT_CHARACTERISTIC_B9874E0E_B0E9_4F41_B527_6F2D4171189B_01_CLIENT_CONFIGURATION_HANDLE

#define PERIOD_MS 1000

static uint8_t adv_data[] = {
    2, BLUETOOTH_DATA_TYPE_FLAGS, 0x06,
    9, BLUETOOTH_DATA_TYPE_COMPLETE_LOCAL_NAME, 'P', 'i', 'c', 'o', ' ', 'B', 'L', 'E',
    17, BLUETOOTH_DATA_TYPE_COMPLETE_LIST_OF_128_BIT_SERVICE_CLASS_UUIDS,
    0x9B, 0x18, 0x71, 0x41, 0x2D, 0x6F, 0x27, 0xB5, 0x41, 0x4F, 0xE9, 0xB0, 0x0C, 0x4E, 0x87, 0xB9,
};
_Static_assert(sizeof(adv_data) <= 31, "advertising data is too long");

static hci_con_handle_t connection = HCI_CON_HANDLE_INVALID;
static bool notify_enabled;
static bool led_on;
static uint32_t counter;
static btstack_timer_source_t timer;

static uint16_t on_read(hci_con_handle_t con, uint16_t handle, uint16_t offset, uint8_t *buffer, uint16_t size) {
    switch (handle) {
        case LED_VALUE:
            return att_read_callback_handle_byte(led_on, offset, buffer, size);
        case COUNTER_VALUE:
            return att_read_callback_handle_little_endian_32(counter, offset, buffer, size);
        case COUNTER_CONFIG:
            return att_read_callback_handle_little_endian_16(notify_enabled, offset, buffer, size);
        default:
            return 0;
    }
}

static int on_write(hci_con_handle_t con, uint16_t handle, uint16_t mode, uint16_t offset, uint8_t *buffer, uint16_t size) {
    switch (handle) {
        case LED_VALUE:
            if (size != 1) return ATT_ERROR_INVALID_ATTRIBUTE_VALUE_LENGTH;
            led_on = buffer[0] != 0;
            cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, led_on);
            printf("LED: %d\n", led_on);
            break;
        case COUNTER_CONFIG:
            if (size != 2) return ATT_ERROR_INVALID_ATTRIBUTE_VALUE_LENGTH;
            notify_enabled = little_endian_read_16(buffer, 0) == GATT_CLIENT_CHARACTERISTICS_CONFIGURATION_NOTIFICATION;
            printf("Notifications: %d\n", notify_enabled);
            break;
    }
    return 0;
}

static void on_timer(btstack_timer_source_t *ts) {
    counter++;
    if (notify_enabled) att_server_request_can_send_now_event(connection);

    btstack_run_loop_set_timer(ts, PERIOD_MS);
    btstack_run_loop_add_timer(ts);
}

static void on_event(uint8_t type, uint16_t channel, uint8_t *packet, uint16_t size) {
    if (type != HCI_EVENT_PACKET) return;

    switch (hci_event_packet_get_type(packet)) {
        case ATT_EVENT_CONNECTED:
            connection = att_event_connected_get_handle(packet);
            printf("Connected\n");
            break;
        case ATT_EVENT_CAN_SEND_NOW: {
            uint8_t value[4];
            little_endian_store_32(value, 0, counter);
            att_server_notify(connection, COUNTER_VALUE, value, sizeof(value));
            break;
        }
        case ATT_EVENT_DISCONNECTED:
            connection = HCI_CON_HANDLE_INVALID;
            notify_enabled = false;
            printf("Disconnected\n");
            break;
    }
}

static void start_advertising(void) {
    bd_addr_t no_address = {0};
    gap_advertisements_set_params(160, 160, 0, 0, no_address, 0x07, 0);
    gap_advertisements_set_data(sizeof(adv_data), adv_data);
    gap_advertisements_enable(1);
}

int main(void) {
    stdio_init_all();
    if (cyw43_arch_init()) return 1;

    l2cap_init();
    sm_init();
    att_server_init(profile_data, on_read, on_write);
    att_server_register_packet_handler(on_event);

    start_advertising();

    timer.process = on_timer;
    btstack_run_loop_set_timer(&timer, PERIOD_MS);
    btstack_run_loop_add_timer(&timer);

    hci_power_control(HCI_POWER_ON);
    btstack_run_loop_execute();
}
{% endhighlight %}

## Build and flash

{% highlight sh %}
cmake -B build
cmake --build build -j8
{% endhighlight %}

The result is `build/pico_ble.uf2`. To put it on the board:

1. Hold the **BOOTSEL** button and connect the USB cable.
2. A new disk with the name `RP2350` appears.
3. Copy the `.uf2` file there. The board restarts by itself.

Or, if u have `picotool`, without touching the button (after the first flash):

{% highlight sh %}
# -f restarts the board into boot mode, -x runs the program after
picotool load -f -x build/pico_ble.uf2
{% endhighlight %}

> If u built the project with a wrong `PICO_BOARD`, delete the `build` folder before the next try. CMake remembers the old value.

## Test with a phone

With nRF Connect or LightBlue:

1. Start a scan and find **Pico BLE**.
2. Connect. U should see a service that starts with `B9874E0C`.
3. Open the characteristic `...0D` and write `01` as a byte (hex). The LED turns on. Write `00` - it turns off.
4. Open `...0E` and subscribe. A new value comes every second.

The counter comes as 4 bytes, the smallest first: `2A 00 00 00` is 42.

At the same time, u can look at the log over USB:

{% highlight sh %}
# the name of the port can be different; Ctrl+A, then K - to exit
screen /dev/tty.usbmodem* 115200
{% endhighlight %}

Here u will see `Connected`, `LED: 1`, `Notifications: 1` and `Disconnected` - everything that we print in the handlers.

## What to check if it doesn't work

| Problem | Reason |
|---|---|
| `btstack.h` not found | submodules are not downloaded, or `PICO_BOARD` is not `pico2_w` |
| `#error` about some `MAX_...` or `HCI_...` | this option is missing in `btstack_config.h` |
| The device is not visible | the app has a filter, or another phone is already connected |
| The device is visible, but without a name | check the length bytes in `adv_data` |
| The app finds it only without a service filter | the UUID in `adv_data` is not reversed |
| Connected, but services are old | the phone uses a cache, see below |
| No notifications | the phone didn't subscribe |
| The log is empty | the port was opened after the message was printed |

## Pitfalls

1. **iOS cache** - iOS remembers services of a device. If u changed the `.gatt` file and the phone still shows the old version, turn Bluetooth off and on, or restart the phone.
2. **Name cache** - the same about the name. iOS can show the one from `GAP_DEVICE_NAME` instead of the advertised one, so keep them equal.
3. **Long work in callbacks** - our callbacks run in the background, from interrupts. Don't put `sleep_ms` or a slow sensor there, just save the value and process it in another place.
4. **Security** - this example has no pairing, so anyone nearby can connect and switch your LED. For an LED it's fine, for a door lock - definitely not ;]. Look at `ENABLE_LE_SECURE_CONNECTIONS` in the config and at the encryption flags for the `.gatt` file in the BTstack manual.
5. **Antenna** - it's on the side opposite to USB. Keep metal, wires and a battery away from it.

> Most of the problems on the phone side are a separate topic. I described them in [BLE pitfalls]({% post_url 2018-04-28-ble-pitfalls %}) - sniffers, testing apps, logs and other things that help to find out who is wrong, the app or the device.

## Conclusions

BLE looks scary because of the amount of terms and settings. But the firmware itself is just a few simple pieces: a description of the service, 2 functions for read and write, a timer and 3 events. Everything else is configuration that u write once.

From here, replace `counter` with a value from your sensor, and u have a real device.

[download full source]({% link assets/posts/images/2026-12-20-ble-on-raspberry-pi-pico-2-w/pico_ble.zip %})

## Related articles

* [BLE pitfalls]({% post_url 2018-04-28-ble-pitfalls %}) - working with BLE from the iOS side

## Resources

* [Pico SDK](https://github.com/raspberrypi/pico-sdk)
* [Pico examples, Bluetooth](https://github.com/raspberrypi/pico-examples/tree/master/bluetooth)
* [BTstack manual](https://bluekitchen-gmbh.com/btstack/)
* [Connecting to the Internet with Raspberry Pi Pico W](https://datasheets.raspberrypi.com/picow/connecting-to-the-internet-with-pico-w.pdf)
* [Raspberry Pi Pico 2 W datasheet](https://datasheets.raspberrypi.com/picow/pico-2-w-datasheet.pdf)
* [nRF Connect for Mobile](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-mobile)
* [LightBlue](https://punchthrough.com/lightblue/)
