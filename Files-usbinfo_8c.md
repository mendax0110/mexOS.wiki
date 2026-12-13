---
title: user/bin/usbinfo.c

---

# user/bin/usbinfo.c



## Functions

|                | Name           |
| -------------- | -------------- |
| void | **[print_port_state](Files/usbinfo_8c#function-print-port-state)**(const struct usb_controller_info * controller, const uint32_t port)<br>Prints the status of a USB port on a controller.  |
| void | **[print_controller_info](Files/usbinfo_8c#function-print-controller-info)**(const struct usb_controller_info * controller)<br>Prints information about a USB controller, including its type and the state of its ports.  |
| int | **[main](Files/usbinfo_8c#function-main)**(void )<br>Entry point for the usbinfo utility.  |


## Functions Documentation

### function print_port_state

```cpp
static void print_port_state(
    const struct usb_controller_info * controller,
    const uint32_t port
)
```

Prints the status of a USB port on a controller. 

**Parameters**: 

  * **controller** Pointer to the USB controller info 
  * **port** The index of the USB port 


### function print_controller_info

```cpp
static void print_controller_info(
    const struct usb_controller_info * controller
)
```

Prints information about a USB controller, including its type and the state of its ports. 

**Parameters**: 

  * **controller** The USB controller information structure 


### function main

```cpp
int main(
    void 
)
```

Entry point for the usbinfo utility. 

**Return**: Exit code 



## Source code

```cpp
#include "runtime.h"
#include "../../shared/usb_abi.h"

static void print_port_state(const struct usb_controller_info* controller, const uint32_t port)
{
    user_print("  Port ");
    user_print_dec((int)port);
    user_print(": ");

    if (controller->connected_ports & (1u << port))
    {
        user_print("connected");

        if (controller->enabled_ports & (1u << port))
        {
            user_print(", enabled");
        }
        else
        {
            user_print(", disabled");
        }

        user_println(" (enumeration pending)");
        return;
    }

    user_println("empty");
}

static void print_controller_info(const struct usb_controller_info* controller)
{
    user_print("Controller ");
    user_print_dec((int)controller->index);
    user_print(": ");

    switch (controller->type)
    {
        case USB_CONTROLLER_UHCI:
            user_println("UHCI");
            break;
        case USB_CONTROLLER_EHCI:
            user_println("EHCI");
            break;
        default:
            user_println("Unknown controller");
            return;
    }

    user_print("  Ports: ");
    user_print_dec((int)controller->port_count);
    user_print("\n");

    if (!(controller->flags & USB_CONTROLLER_PORT_STATUS_AVAILABLE))
    {
        user_println("  Port status: unavailable");
        return;
    }

    for (uint32_t port = 0; port < controller->port_count; port++)
    {
        print_port_state(controller, port);
    }
}

int main(void)
{
    struct usb_system_info info;

    if (usb_get_info(&info) != 0)
    {
        user_println("usbinfo: failed to query USB status");
        return 1;
    }

    user_println("USB host-controller status");
    user_println("--------------------------");

    user_print("Controllers detected: ");
    user_print_dec((int)info.controller_count);
    user_print("\n");

    user_print("Connected ports: ");
    user_print_dec((int)info.connected_port_count);
    user_print("\n");

    user_print("Enumerated devices: ");
    user_print_dec((int)info.enumerated_device_count);
    user_print("\n\n");

    if (info.controller_count == 0)
    {
        user_println("No supported USB host controllers detected.");
        return 0;
    }

    for (uint32_t i = 0; i < info.controller_count; i++)
    {
        const struct usb_controller_info* controller = &info.controllers[i];

        print_controller_info(controller);
    }

    if (info.enumerated_device_count == 0)
    {
        user_println("No USB devices have been enumerated.");
    }

    return 0;
}
```


-------------------------------

Updated on 2026-12-13 at 15:06:17 +0000
