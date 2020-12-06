The Vishay CNY70 is a "reflective optical sensor with transistor output".

https://www.vishay.com/docs/83751/cny70.pdf

It is a small epoxy-potted device containing an infrared LED, and an infrared sensitive phototransistor. A string of the LEDs can be powered together with a constant current source, ideally linear to eliminate noise. The phototransistor's signal can be read as part of a current loop, reducing stray noise.

# Operation

The LED portion is relatively straightforward. Ideally we want to ensure constant optical power output, but we'll settle for extremely stable constant current supply and cross our fingers.

The phototransistor is somewhat more subtle. We apply a voltage across the collector and emitter, and get our signal our as current on the collector pin. If you take a look at the I_c vs V_ce chart in the datasheet (figure 6) you'll notice that V_ce affects the current (along with the incoming infrared light which we actually want to measure). If we do the simple thing, and put a resistor above (or below) the phototransistor, and measure the voltage between the two, our signal becomes more complicated. As the current through the resistor rises, the voltage increases, which eats into V_ce. If our total voltage across the pair is V, then V - I_c(V_ce)*R = V_ce. That's a complication we might not want. We should really use a transimpedance amplifier, so that we can hold V_ce fixed. Since our current only ever flows in one direction, we can set the positive terminal of the amplifier to our V_Ref (2.50V), power the amp with V_DDA (3.3V), and we'll have plenty of headroom for even a non-rail-to-rail opamp to convert 0mA to V_ref.

# Behavioral Notes

The phototransistor demonstrated a sensitive to my white LED bench light. 120Hz ripple was present on the output when my light was on, and was eliminated when the sensor was covered by something opaque.

CyberGene has also demonstrated that his piano is sensitive to sunlight, which does has an infrared component.

Care should be taken when designing mechanisms/enclosures to reduce the stray light that the sensors are subjected to.