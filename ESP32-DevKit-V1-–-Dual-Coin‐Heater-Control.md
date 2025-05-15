<html><head></head><body><h1>ESP32 Coin Acceptor Heater Control System</h1>
<h2>Overview</h2>
<p>This ESPHome project uses an <strong>ESP32 DevKit v1</strong> to control two heaters via a dual coin acceptor interface. The display uses <strong>TM1637 4-digit displays</strong> (shared data and clock lines), and heaters are controlled using <strong>ESPsomfyRTS</strong> via Home Assistant. The ESP has only two physical buttons to start/stop each heater. Coin insertion adds runtime based on the price-per-kWh and power consumption.</p>
<hr>
<h2>Hardware Used</h2>
<ul>
<li>
<p>ESP32 DevKit v1</p>
</li>
<li>
<p>2x XH-M916 coin acceptors</p>
</li>
<li>
<p>2x TM1637 4-digit LED displays</p>
</li>
<li>
<p>2x pushbuttons (for start/stop)</p>
</li>
<li>
<p>1x solenoid (for coin tray release)</p>
</li>
<li>
<p>Home Assistant</p>
</li>
<li>
<p>ESPsomfyRTS (for heater control via HA)</p>
</li>
<li>
<p>Optional: Relay/MOSFET for solenoid</p>
</li>
</ul>
<hr>
<h2>Features</h2>
<ul>
<li>
<p>Two independent heaters (start/stop control)</p>
</li>
<li>
<p>Coin input per heater, configurable rate</p>
</li>
<li>
<p>Real-time display of remaining time per heater</p>
</li>
<li>
<p>Home Assistant integration (for runtime, control and brightness)</p>
</li>
<li>
<p>Solenoid output to open the coin tray</p>
</li>
<li>
<p>Display dimming via Home Assistant (as if it's a dimmable light)</p>
</li>
</ul>
<hr>
<h2>Wiring Summary</h2>

Function | GPIO Pin
-- | --
Coin Acceptor 1 | GPIO18
Coin Acceptor 2 | GPIO19
Start/Stop Button 1 | GPIO21
Start/Stop Button 2 | GPIO22
TM1637 CLK (shared) | GPIO23
TM1637 DIO (shared) | GPIO25
Solenoid output | GPIO26


<hr>
<h2>YAML Configuration</h2>
<p>You will need to copy the actual working ESPHome YAML configuration from your working system. Key elements to include:</p>
<ul>
<li>
<p>Two <code inline="">pulse_counter</code> sensors for each coin acceptor</p>
</li>
<li>
<p>Two <code inline="">globals</code> for runtime per heater</p>
</li>
<li>
<p>Two TM1637 <code inline="">display</code> blocks with logic to show HH:MM and blink when running</p>
</li>
<li>
<p>A <code inline="">light</code> template for display brightness (controlled via Home Assistant)</p>
</li>
<li>
<p><code inline="">binary_sensor</code> blocks for each start/stop button</p>
</li>
<li>
<p><code inline="">switch</code> block for solenoid</p>
</li>
<li>
<p>Home Assistant <code inline="">number</code> helpers for <code inline="">prijs_per_kwh</code> and <code inline="">wattage</code></p>
</li>
<li>
<p>Interval block to count down seconds and update display</p>
</li>
</ul>
<hr>
<h2>Home Assistant Setup</h2>
<p>You can add helpers:</p>
<ul>
<li>
<p><code inline="">number.wattage_heater1</code></p>
</li>
<li>
<p><code inline="">number.wattage_heater2</code></p>
</li>
<li>
<p><code inline="">number.prijs_per_kwh</code></p>
</li>
<li>
<p><code inline="">light.display_munt</code></p>
</li>
</ul>
<p>You also need to expose:</p>
<ul>
<li>
<p><code inline="">switch.in_bedrijf_1</code>, <code inline="">switch.in_bedrijf_2</code></p>
</li>
<li>
<p><code inline="">sensor.betaalde_seconden_1</code>, <code inline="">sensor.betaalde_seconden_2</code></p>
</li>
<li>
<p><code inline="">switch.muntbak_opener</code></p>
</li>
</ul>
<hr>
<h2>Example Use</h2>
<ul>
<li>
<p>User inserts €0.50 in heater 1</p>
</li>
<li>
<p>The ESP calculates how long this amount will power an 1800W heater</p>
</li>
<li>
<p>Display shows remaining HH:MM</p>
</li>
<li>
<p>Pressing the heater 1 start/stop button toggles the heater on/off</p>
</li>
<li>
<p>When runtime ends, heater shuts off automatically</p>
</li>
</ul>
<hr>
<h2>Credits</h2>
<p>Built using ESPHome, TM1637 display driver, Home Assistant, and ESPsomfyRTS.</p></body></html>