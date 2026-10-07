<h1>PERTINENT INFORMATION</h1>

<h2>1. Background</h2>
<p>People who work at a desk for long hours often interrupt their work to reach for small items such as pens, phones and notes. Desk organisers store these items but cannot hand them over, and full-size service robots are too large and costly for a student desk. A small desk assistant robot built from Arduino-compatible parts can fill this gap by storing items and delivering them on request.</p>

<h2>2. User Information</h2>
<ul>
  <li><b>Primary users:</b> students, programmers and office workers who spend long hours at a desk.</li>
  <li><b>Secondary users:</b> people with limited mobility, for whom reaching for items is difficult.</li>
  <li><b>User needs:</b> items kept in one place, hands-free delivery, safe movement near the body, clear feedback, a simple setup, and an affordable price.</li>
</ul>

<h2>3. Existing Solutions</h2>
<table>
  <thead>
    <tr><th>Solution</th><th>What it does</th><th>Limitation</th></tr>
  </thead>
  <tbody>
    <tr><td>Desk organisers and pen stands</td><td>Store pens, phones and stationery</td><td>Cannot move or deliver items</td></tr>
    <tr><td>Wireless charging phone stands</td><td>Hold and charge a phone</td><td>Fixed position, no handover</td></tr>
    <tr><td>Hobby robotic arm kits</td><td>Pick and place light objects</td><td>No storage, sensing or user interaction built in</td></tr>
    <tr><td>Commercial service robots</td><td>Fetch and carry objects</td><td>Large, expensive and not meant for a desk</td></tr>
  </tbody>
</table>

<h2>4. Technical Information</h2>
<table>
  <thead>
    <tr><th>Component</th><th>Relevant information</th></tr>
  </thead>
  <tbody>
    <tr><td>Arduino Uno</td><td>ATmega328P microcontroller running at 5V, with 14 digital pins (6 of them PWM), enough for servos, sensors, buttons and an LCD.</td></tr>
    <tr><td>Servo motors (SG90 / MG90S)</td><td>Run on about 4.8 to 6V and carry only light loads (about 2 kg-cm of torque), so the arm must be light. They draw current spikes, so they need their own 5V supply with a common ground.</td></tr>
    <tr><td>HC-SR04 ultrasonic sensor</td><td>Measures distance of roughly 2 cm to 4 m at 5V. Used to detect the user's hand and obstacles.</td></tr>
    <tr><td>HC-05 Bluetooth module</td><td>Serial communication with a phone over a range of about 10 m. Used to send commands wirelessly.</td></tr>
    <tr><td>16x2 LCD with I2C</td><td>Shows status text using only two data pins.</td></tr>
    <tr><td>LEDs and buzzer</td><td>Give quick visual and audio feedback on the robot's state.</td></tr>
  </tbody>
</table>

<h2>5. Safety and Standards</h2>
<ul>
  <li>The robot runs on low-voltage 5V power, which lowers the electrical risk to the user.</li>
  <li>The arm moves slowly and stops when the sensor detects an obstacle, to avoid pinching or hitting the user.</li>
  <li>Safety requirements for personal care robots are covered in ISO 13482, which can be used as a reference for the design.</li>
  <li>A stop button gives the user a manual way to halt the arm at any time.</li>
</ul>

<h2>6. Market and Cost</h2>
<p>All the main parts (Arduino, servos, sensors, Bluetooth module and display) are low-cost and easy to buy in India, which keeps the project affordable for a student team.</p>

<h2>7. Key Findings</h2>
<ul>
  <li>No low-cost product on the market both stores items and hands them to the user.</li>
  <li>Servo torque limits the payload to light items such as a pen or a phone.</li>
  <li>A separate servo power supply and an obstacle sensor are important for reliability and safety.</li>
  <li>Both a Bluetooth app and physical buttons should be provided so the robot still works if one fails.</li>
</ul>