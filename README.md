# homeassistant-goecontroller-mqtt

This is a Home Assistant custom component written for the [go-eController](https://go-e.com/en/products/go-e-controller).

If it wouldn't have been for [**@syssi**](https://github.com/syssi) and his [go-eCharger component](https://github.com/syssi/homeassistant-goecharger-mqtt) this component may never have been created. A huge thanks to him :heart:!

![Lovelace entities card](lovelace-entities-card.png "Lovelace entities card")

## Installation

On Home Assistant 2026.11 or newer, install this custom component from the Marketplace (Settings → Marketplace). On older versions, use HACS.

## Configuration

Use the Web UI (Config flow) to add the "go-eController" integration. You have to know the `serial number` (6 digits) of your device. Please don't forget to enable the MQTT API (v2) via the go-e Controller app first.

## References

- https://github.com/goecharger/go-eController-API-v2/blob/main/apikeys-en.md
