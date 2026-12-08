<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Privacy Policy — SDR Multitool</title>
  <style>
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; max-width: 780px; margin: 40px auto; padding: 0 20px; line-height: 1.6; color: #1f2937; }
    h1, h2 { color: #0f172a; }
    .meta { color: #64748b; font-size: 0.92rem; margin-bottom: 24px; }
  </style>
</head>
<body>
  <h1>Privacy Policy for SDR Multitool</h1>
  <p class="meta">Package: <code>com.sdrmultitool.app</code> &bull; Last updated: December 2026</p>

  <p><strong>SDR Multitool</strong> is a local, offline-first Software-Defined Radio (RTL-SDR) receiver, spectrum analyzer, and RF signal decoder. We respect your privacy and do not operate backend servers that collect, store, sell, or share your personal data.</p>

  <h2>1. Data Collection and Sharing</h2>
  <p>SDR Multitool <strong>does not collect, transmit, or share</strong> any personal information, analytics, advertising identifiers, or RF reception logs with the developer or third parties.</p>

  <h2>2. Permissions Used (Strictly On-Device)</h2>
  <ul>
    <li><strong>Location (Fine / Coarse Location):</strong> Used strictly on your device to display your current position on the map, tag received ISM sensor detections locally in your on-device database, and compute distance/bearing to decoded ADS-B aircraft and AIS vessels. Your location is never uploaded to our servers.</li>
    <li><strong>USB Host (USB OTG):</strong> Used solely to communicate with an attached RTL-SDR (RTL2832U) USB dongle.</li>
    <li><strong>Foreground Service &amp; Notifications:</strong> Used only while you actively run live RF reception, spectrum analysis, or scanning so Android does not terminate the radio stream when the screen turns off.</li>
    <li><strong>Internet / Network Access:</strong> Used exclusively to download public map tiles from OpenStreetMap (<code>tile.openstreetmap.org</code>) and, if you choose RTL-TCP mode, to connect to the local/remote <code>rtl_tcp</code> server address you manually enter.</li>
  </ul>

  <h2>3. Local Storage &amp; User Exports</h2>
  <p>Decoded sensor history, frequency bookmarks, scanner CSV logs, IQ recordings (<code>.cu8</code>), and audio recordings (<code>.wav</code>) are stored exclusively in your device's local app storage. Data leaves your device only when you explicitly tap Export or Share.</p>

  <h2>4. Third-Party Services</h2>
  <p>When viewing the Map tab, map tiles are fetched directly from OpenStreetMap servers, subject to the <a href="https://osmfoundation.org/wiki/Privacy_Policy">OpenStreetMap Foundation Privacy Policy</a>.</p>

  <h2>5. Children's Privacy</h2>
  <p>SDR Multitool is a technical radio utility intended for general audiences and does not knowingly collect data from children.</p>

  <h2>6. Contact</h2>
  <p>If you have questions about this Privacy Policy, please contact the developer via the support email listed on the Google Play Store page for SDR Multitool.</p>
</body>
</html>
