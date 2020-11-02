The Vishay CNY70 is a "reflective optical sensor with transistor output".

https://www.vishay.com/docs/83751/cny70.pdf

It is a small epoxy-potted device containing an infrared LED, and an infrared sensitive phototransistor. A string of the LEDs can be powered together with a constant current source, ideally linear to eliminate noise. The phototransistor's signal can be read as part of a current loop, reducing stray noise.

# Behavioral Notes

The phototransistor demonstrated a sensitive to my white LED bench light. 120Hz ripple was present on the output when my light was on, and was eliminated when the sensor was covered by something opaque.

CyberGene has also demonstrated that his piano is sensitive to sunlight, which does has an infrared component.

Care should be taken when designing mechanisms/enclosures to reduce the stray light that the sensors are subjected to.