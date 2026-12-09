# Mugi Ground Mist

A ReShade effect for Final Fantasy XIV. Low banks and fine wisps follow the same ground-level flow. Nearby movement and supported visible ability effects can push the mist.

1. Install [Mugishade addon64](https://github.com/notmugi/Mugishade-addon64/releases/latest) and [mugishade bridge](https://github.com/notmugi/mugishade-bridge). The shader needs their world, depth and terrain data; it is not a standalone screen-space fog effect.
2. Copy `MugiGroundMist.fx` into your ReShade shader search path alongside the standard `ReShade.fxh`. If you installed the shader from the add-on ZIP, replace that copy rather than adding a duplicate.
3. Enable **Mugi Ground Mist** on the ReShade Home tab. Adjust bank density, height, wisp strength and fluid push in the preset. Mist is gated by outdoor conditions, weather and time of day.

Ability wakes also require the [locally generated shader cache](https://github.com/notmugi/Mugishade-addon64#readme). The cache is not included here. For preset examples, see [Mugishade presets](https://github.com/notmugi/Mugishade-presets).
