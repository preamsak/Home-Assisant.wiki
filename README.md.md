<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌟 Securely Exposing Home Assistant VM to Internet with Tailscale</h1>
<p><a href="https://github.com/"><img src="https://img.shields.io/badge/Made%20with-Love-red.svg" alt="Made-With-Love"></a><br>
<a href="https://www.vmware.com/products/workstation-pro.html"><img src="https://img.shields.io/badge/Platform-VMware%20Workstation-blue.svg" alt="VMware-Workstation"></a><br>
<a href="https://tailscale.com/"><img src="https://img.shields.io/badge/Network-Tailscale-green.svg" alt="Tailscale-VPN"></a></p>
<hr>
<h2>🚀 Project Overview</h2>
<p>This project documents how I set up <strong>Home Assistant</strong> inside a <strong>VMware Workstation</strong> virtual machine,<br>
and made it <strong>securely accessible over the Internet</strong> without needing public IP addresses or risky port forwarding, using <strong>Tailscale</strong>.</p>
<hr>
<h2>🛠️ Environment Details</h2>

Component | Version / Info
-- | --
Host Machine | Windows PC (Wi-Fi connection)
Virtualization | VMware Workstation Pro
VM OS | Home Assistant OS
Networking Mode | Bridged (Wi-Fi enabled)
VPN Network | Tailscale


<hr>
<h2>🛡️ Why Use Tailscale?</h2>
<ul>
<li>
<p>🔐 End-to-End Encryption</p>
</li>
<li>
<p>🌐 Private network overlay</p>
</li>
<li>
<p>🚀 No firewall/router changes needed</p>
</li>
<li>
<p>🔥 Works across mobile data, Wi-Fi, any network</p>
</li>
<li>
<p>🧘‍♂️ Extremely simple setup, automatic reconnection</p>
</li>
</ul>
<hr>
<h2>📈 Future Improvements (Optional)</h2>
<ul>
<li>
<p>Setup <strong>Tailscale Funnel</strong> for public HTTPS access without client apps.</p>
</li>
<li>
<p>Configure <strong>Let's Encrypt</strong> with <strong>DuckDNS</strong> for native HTTPS on Port 8123.</p>
</li>
<li>
<p>Enable <strong>MagicDNS</strong> for easier device naming.</p>
</li>
</ul>
<hr>
<h2>🏁 Final Status: <strong>Success!</strong></h2>
<ul>
<li>
<p>Home Assistant VM is now remotely accessible in a private and secure way.</p>
</li>
<li>
<p>No need to worry about CG-NAT, Public IPs, or complicated router setups.</p>
</li>
<li>
<p>Smooth, fast, and reliable connection via Tailscale VPN.</p>
</li>
</ul>
<hr>
<blockquote>
<p>Made with ❤️ by [YourName]<br>
<em>If this helped you, feel free to ⭐️ star this repo!</em></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>
