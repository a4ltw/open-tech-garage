Testing & Evaluation Sheet

Tor Browser
1.​ Tool Overview
Name:

Tor Browser

Category:

Browser

Purpose:

Tor Browser is a free, privacy-focused web browser that uses the Tor
network to encrypt traffic and protect users' anonymity online.

Date

4/2/25

Status:

Deployed
​ Operational - Actively running/maintained
​ In Testing - Currently being evaluated or piloted
​ Inactive/Deprecated - No longer maintained or functional

Deployment Architecture:

​ A standalone software - Runs entirely locally (e.g., runs on
computer and doesn’t depend on external server)

​ A locally hosted service with separate server and client
component - Run both backend/frontend yourself (e.g., backend
could be on a local network, or self-hosted on cloud)
​ A service with a local client that’s hosted by a third party - You
install a client on your device, but it connects to and depends on a
remote server (e.g., Signal: install app (client), but Signal’s servers
handle message relaying, etc.)
Tor Browser is a software that runs locally on a computer but
connects to the Tor network to surf the web.
​ A service that is hosted by a third party but can also be self-hosted
Version:

14.5a6

2.​ Installation & Setup
OS Compatibility

Windows, Linux, macOS, Android

Installation Manual:

Yes
https://tb-manual.torproject.org/about/

Installation Steps:

1.​ Open a search engine and enter "Tor Browser" or "Download
Tor Browser" in the search bar.
2.​ Click on the official "Download Tor Browser" link from the
Tor Project website.
3.​ On the download page, select the appropriate version for your
operating system (Windows, macOS, Linux, or Android).
4.​ Click the Download button and wait for the file to finish
downloading.
5.​ Once the download is complete, launch the installer, select
your preferred language, and choose a destination folder for the
installation.
6.​ Follow the on-screen instructions to complete the installation
process.
https://gitlab.torproject.org/tpo/applications/tor-browser

Mention if command-line
setup or special
configurations are needed

There is no command line setup required for the Tor Browser as it
comes with a graphical installer (command-line options are useful for
scripting, automation, or advanced configurations but not necessary).

Common Installation Issues
& Fixes:

1.​ Troubleshooting Guide (provided by Tor):
https://tb-manual.torproject.org/troubleshooting/

User Documentation:

Yes

Required Technical
Knowledge

Intermediate (an average user can easily install the browser and begin
using it, but requires more technical knowledge on what configurations
or security features to use).

3.​ Testing & Evaluation
Category
Operational Functionality:

Details
Functionality
●​ The Tor Browser performs its intended function of
properly avoiding surveillance and ensuring privacy
while online. It routes internet traffic through a series
of volunteer-run networks of relays in the Tor
network. Each relay only knows its immediate
predecessor and successor, making it extremely
difficult to trace the full path back to the user — a
technique known as onion routing.
●​ Tor generally runs without broken features and bugs
and large scale issues are uncommon as thousands of
people contribute to running and maintaining the
browser.

Score

○​ During testing, the Tor Browser was
downloaded easily and web surfing was
intuitive, showing no signs or bugs.
Internet Dependence:
●​ Does not have offline functionality (this is not a
disadvantage as it is a tool for internet browsing).
●​ Tor enables anonymous communication by hiding the
user's IP address and directing it through a network of
relays managed by volunteers.
●​ 2G/3G networks: not recommended due to the slow
speeds and high latency, which can make browsing
and using Tor significantly slower and less reliable.
Localization & Language Support
●​ Languages: Tor has published and translated this
software for many different languages. There are 32
languages that have 90-100% of it translated
○​ Chinese [Simplified & Traditional], Thai,
Vietnamese, Korean, Japanese
Mobile Accessibility
●​ Optimized for mobile-accessibility, mainly for
Androids
Usability for Non-Technical
Users

Ease of Installation & Deployment
●​ How easy is it to install & configure?
○​ The base installation is pretty easy for users
following the steps above and the
documentation provided. For those setting up
Tor nodes or other privacy tools, the
installation/setup is more complex.
●​ Are setup guides, manuals and FAQ’s well
maintained?
○​ The setup guides, manuals, and FAQ’s are
well maintained and pretty extensive and a
link to the manual is provided above.
●​ Time the installation process
○​ 30 seconds
User Onboarding Experience
●​ Does it provide documentation for first time users?
○​ Tor maintains a sizable documentation
repository that includes community
guidelines and technical instructions
especially for first time users.

https://tb-manual.torproject.org/running-tor-b
rowser/
Technical Experience Level Required
●​ Can non-technical users easily navigate the tool?
○​ Tor is designed to be accessible to all users
regardless of technical knowledge; however,
non-technical users may find it more
challenging to navigate and utilize the full
anonymity and security capabilities.
■​ Default: Tor attempts to connect
without bridges.
■​ In heavily censored countries like
China, direct connections are often
blocked — not just technically, but
politically risky. Even if the content
of your traffic is encrypted and
hidden, the mere fact that you're
accessing the Tor network can be
suspicious. Authorities may not know
what you're doing, but they know
you're doing something worth hiding
— and that alone can draw unwanted
attention.
■​ This might make non-technical users
think Tor is unsafe without having
the knowledge on bridges and
pluggable transports like obfs4. Also,
configuring some of these bridges or
transports is unintuitive and not very
heavily documented.
●​ Is the interface intuitive?
○​ The interface of Tor is very straightforward
using the Tor Browser for advanced users.
For non-technical users the privacy settings
and security features may be a little confusing
at first but the search engine is pretty
intuitive.
Security & Privacy
Strength

Encryption Standards
●​ What security protocols are used?
○​ Multilayer Encryption (Onion Routing): Each
packet encrypted three times before randomly
being sent to three Tor nodes. In order to

prevent any one node from knowing both the
sender and the destination, each relay
removes one layer of encryption, similar to
peeling an onion.
○​ Security Protocols: TLS 1.2+ → Protects
client-entry node communication, AES-256
→ Encrypted relay traffic, RSA-4096 →
Secure key exchange & relay authentication,
SHA-3 → Data integrity verification,
Diffie-Hellman → Perfect Forward Secrecy
(unique session keys).
Censorship resilience
●​ Censorship Resistance: Tor has built in bridges that
help users bypass censorship and access the Tor
network in regions that it is blocked (More
information in “Why is this useful to civil societies in
authoritarian environments?” section).
Vulnerability: Its Resilience against known threats
●​ There are some potential vulnerabilities. They got a
security assessment by Cure53 (cybersecurity
company) and was published in January 2024 (they
also provided suggestions).
○​ https://www.torproject.org/about/reports/
■​ Key risks included potential
denial-of-service (DoS) attacks, user
impersonation in chat services, and
vulnerabilities in the Android app
that could be exploited by malicious
software on unpatched phones. These
issues don’t undermine the core
anonymity network itself but
highlight the importance of keeping
Tor tools updated and using them on
secure devices.
■​ Bottom line: For everyday users, Tor
remains one of the best tools for
anonymity — but, like any tech, it's
not invincible. Staying updated and
cautious is key.
Comparison with Known Standards
●​ One of the best softwares for anonymity is the Tor
Browser. Tor is frequently suggested as a crucial tool
for preserving privacy and resisting surveillance by

the Electronic Frontier Foundation (EFF), a leading
digital rights organization.
Data Minimization
●​ As stated by their most recent audit, they only collect
the necessary data and that data is being stored
securely.
Privacy Policy Accessibility and Clarity
●​ “Tor Browser prevents people from knowing the
websites you visit. Some entities, such as your
Internet Service Provider (ISP), may be able to see
that you're using Tor, but they won't know where
you're going when you do” (Tor Browser Privacy
Policy)
Maintenance/Sustainability

Community support
●​ There is a big and active forum with posts regarding
feedback, support, news, etc. making it easy to get
help and ask questions.
●​ However, the quantity and geographical distribution
of relays run by volunteers have a significant impact
on Tor's effectiveness. This underscores the need of
local relay involvement for performance.
○​ In Taiwan, there are lower numbers of
volunteers running relays which may make
Tor Browser slower.
Development active status
●​ Frequent updates ~ every month there is an update
●​ Status page that shows the current status of various
sites of the TorProject, includes an incident history
■​ https://status.torproject.org/
Funding and Sponsorship
●​ Around $7 million in disclosed funding
●​ Around 28.5% of the revenue was derived from
individual donors, reflecting a growing base of
grassroots support.
●​ Sponsorships:
○​ Open Technology Fund
○​ Sida (Swedish International Development
Cooperation Agency)
○​ Craig Newmark Philanthropies
○​ Ford Foundation
○​ Fastly (provides in-kind support for hosting
Tor update

Performance /
Effectiveness & Reliability

Testing Environment Setup:
●​ Device: Dell XPS 15
●​ OS: Windows
●​ Network: 4G
User Experience Observations
●​ The tool felt relatively smooth when searching
through the browser.
●​ Tor Browser is sometimes slow but that is because of
the extra layer of security and privacy using relay
networks.
Speed & Responsiveness:
●​ Tor's usage of numerous relays to transport traffic can
make it sluggish. Speed is frequently slower than with
conventional surfing techniques, particularly when
visiting highly blocked areas or during periods of
high traffic.
○​ For example, it could be substantially slower
to download reports, access secure
communication networks, or even open
human rights websites with a lot of
documents. Compared to standard internet
rates of 25–100 Mbps, Tor's download speeds
were between 0.5 and 2 Mbps, which is three
to five times slower than ordinary surfing.
This might provide difficulties when working
in settings where every minute matters, such
as those with strict internet control and
surveillance, or while doing time-sensitive
tasks.
https://surfshark.com/blog/tor-browser-slow
Resource Usage:
●​ Tor uses a moderate amount of resources. Because of
the relays, it consumes more resources than a
standard browser, although it's not overly demanding.
When functioning as a relay node, it may use a lot of
resources.
Network Performance:
●​ Tested network efficiency by monitoring bandwidth
consumption with tools like Wireshark.
●​ Tor increases latency and reduces bandwidth due to
the onion-routing mechanism that bounces traffic
through multiple relays.
○​ 100 ms - 30 seconds (Latency depending on
usage)https://metrics.torproject.org/torperf.ht

ml?start=2025-01-01&end=2025-04-01&serv
er=onion&filesize=50kb
■​ 1-10 Mbps (Bandwidth)
Reliability
●​ Since the community is large and in general it is well
liked.
●​ 3rd party cybersecurity audits demonstrate the
security functions of Tor and provide feedback on the
weaknesses and ways to improve.
Deployment
Considerations:

Open Source & Transparency:
●​ The code is available for independent verification.
Cloud vs. Local Deployment:
●​ Designed for local use and doesn’t need AWS/Azure.
●​ Can be run on a cloud server but like a Tor relay or
exit node, not as a typical web browser.
●​ Tor is currently deployed so users do not have to
redeploy if they want to use it and is actively
maintained (security updates every few weeks and
major updates annually), aligned with Firefox ESR
(Extended Support Release) updates.
Dependencies:
●​ No, the Tor Browser itself does not require Docker,
Python, or databases.
●​ However, the Tor network and related services may
have dependencies:
○​ The Tor daemon (tor), which powers the
network, is written in C and does not require
Docker or a database.
○​ Some Tor tools and scripts (e.g., Onion
Services management) may use Python or
other scripting languages.
○​ Running a Tor relay or exit node on a server
does not need a database but may require
specific system configurations.
Post-Deployment Maintenance
●​ Yes, it is easy to maintain after deployment.
●​ If code is forked, modifying the browser’s interface is
similar to Firefox ESR and not too difficult. If
attempting patches for security/networking changes,
that would require much more expertise.
Merge/Sustainability:

●​ How open is the original project to contributions?
○​ The Tor Project is open-source and welcomes
contributions. The source code is available on
GitLab: https://gitlab.torproject.org/.
○​ Developers can contribute by submitting
patches, bug fixes, or new features.
○​ The project has public issue tracking, a
developer guide, and active maintainers
reviewing changes.
●​ Is it easy to submit changes back to the main
repository?
○​ Moderate difficulty—while contributions are
welcome, Tor has strict security and privacy
requirements.
○​ Code changes undergo extensive review
before merging.
○​ Some contributions (especially
security-related) require deep knowledge of
network security and anonymity systems.
○​ Contributors should follow the Tor Project’s
coding guidelines.

4.​ Testing Scenarios
●​ Scenario 1
IP Leak Testing
https://ipleak.net/

Figure 1: Public IP address using Google Chrome (Actual IP masked
due to security reasons)

Figure 2: Public IP address using Tor (Actual IP masked due to
security reasons)
●​ Windows: Open Command Prompt (Win + R, type cmd, hit
Enter), then type ipconfig and look for IPv4 Address under
your active network connection.
●​ Mac: Open Terminal and type ipconfig getifaddr en0 (use en1
for Ethernet), then note your private IP.
●​ Linux: Open Terminal and type ip a, then look for inet under
your active network interface.
●​ As shown in Figure 1 above, Chrome does not block or mask
my actual IP address, making it traceable and revealing
detailed geolocation information. In addition to compromising
privacy, this exposure can locate me within a short radius. This
puts the safety and private information of journalists,
campaigners, and human rights defenders who want to remain
anonymous at serious risk.
●​ As shown in Figure 2 above, Tor effectively masks my actual
IP address, preventing it from being traced back to me. Tor
makes it almost impossible to determine my exact location by
passing my connection via several encrypted bridges rather
than disclosing my actual location. This improves security and
most importantly privacy, offering crucial protection for
journalists, activists, and human rights advocates who must
maintain their anonymity.

●​ Scenario 2
Example of Onion
service

Onion service directories like Ahmia and the Hidden Wiki list various
onion services. You can also use search engines that index onion
service.

5.​ Insights & Recommendations
Key Findings

Strengths:
●​ Easy to download and use
●​ Can hide IP address
●​ Individuals can submit merge requests (pull requests equivalent
in GitLab) and this follows Tor’s contributions guidelines and
strict security standards.
●​ Not all changes are accepted and security and anonymity are
top priorities.
●​ Small fixes (like UI changes) can be merged with review.
●​ Modifications like networking and cryptography require much
more extensive review and testing before they are accepted.
●​ Settings → Connections → Bridges:
○​ Tor has built in bridges that help users bypass
censorship and access the Tor network in regions that it
is blocked.
○​ Normally Tor clients connect to publicly known entry
nodes but bridges act as hidden entry points which are
not publicly listed making it harder to censor and block
them.
○​ Tor Browser includes some specific types of bridges
known as “pluggable transports”, which can help
conceal the fact you’re using Tor.
○​ obfs4:
■​ Makes your Tor traffic look like random data.
May not work in heavily censored regions.

○​

○​

○​

○​

■​ Disguises Tor traffic to prevent deep packet
inspection (DPI) from detecting it.
Snowflake:
■​ Routes your connection through Snowflake
proxies to make it look like you’re placing a
video call, for example.
■​ Volunteer-based evasion, using volunteers’
browsers as proxies
■​ Hard to block as proxies constantly change
meek-azure:
■​ Makes it look like you’re connected to a
Microsoft website, instead of using Tor. May
work in heavily censored regions, but is
usually very slow.
■​ Cloud based evasion, routing traffic through
cloud services
■​ Slower than obfs4 but works in much higher
restrictive environments.
Benefits of Bridges:
■​ Bypass censorship where Tor is blocked
■​ Prevents ISP (Internet Service Provider)
tracking
■​ Onion services (often called the dark web) are
websites that use .onion domains and are only
accessible through the Tor network. If public
guard nodes are blocked, onion services cannot
be accessed. Bridges act as secret entry points,
allowing users to bypass these blocks and
connect to onion services anonymously.
■​ If a country blocks Tor access, a journalist or
activist can use a bridge to connect and
securely visit onion sites (e.g., privacy tools,
whistleblower platforms, or independent news
sources).
■​ Help others access free and open internet by
hosting a bridge. This is a volunteer-based
node that helps censored users in restricted
countries connect to Tor. This supports online
freedom, enhancing privacy for activists,
journalists, and researchers in oppressive
regimes.
Onion Services:

■​ Allows websites and services to be hosted
anonymously without revealing location or IP
address (Ex. example.com->asdf123.onion and
only accessible through Tor browser)
■​ When visiting such a website, your request is
routed through multiple relays, keeping both
the website owner and person accessing it
anonymous.
■​ Enables individuals to carry out their job
without worrying about being tracked,
including NGOs, civil society groups, and
whistleblowers.
■​ This promotes censorship resistance in nations
that restrict websites and privacy as no central
authority is aware of who owns or views the
website.
Weaknesses:
●​ According to 2024 3rd party audit ‘documentation could be
improved to clarify the commitment to user privacy and avoid
any potential data leaks’ & ‘A formal code review process
ought to be implemented, focusing on privacy implications for
all changes. This process should include peer reviews,
automated privacy checks, and regular audits to ensure privacy
considerations are consistently addressed during development.’
●​ Websites can limit down their search results if they can
determine that you have a different screen resolution than other
users. For this reason, running Tor in full screen mode is not
advised nor is installing any browser extensions.
●​ Although Tor exclusively secures communication within the
Tor Browser, many users mistakenly think it encrypts all of
their data. Tor does not cover any other apps, like Zoom or
Spotify.
●​ Tor helps protect your privacy online, but it can't protect you if
your device is already infected — like if someone installed a
keylogger or screen recording malware on your computer.
●​ Do not log into personal accounts (Gmail, Facebook,
Instagram, etc.) or download documents while using Tor as it
breaks anonymity.
Suggested Improvements

●​ User Interface Improvements: UI changes to improve clarity
and navigation
i.​ Enhance dark mode support and accessibility options.

●​ Documentation: Step-by-step installation guides, tutorials for
technical users
i.​ More interactive tutorials for technical users (e.g.,
setting up a Tor relay or Onion Service).
Alternative Tools:

Brave, Mullvad, Librewolf

License:

Mozilla Public License

Cost/Resource Implications

Total Cost of Ownership:
●​ All features of Tor are free
●​ No subscription required.

Why is this useful to civil
societies in authoritarian
environments?

●​ Platform protection/Censorship:
○​ National firewalls in nations like China prevent access
to websites that discuss democracy, human rights, and
independent journalism. Because authorities in these
areas ban known Tor nodes, Tor is frequently
unreachable due to its typical setup. Tor bridges, which
are unpublished relays not included in the public
directory, are what users must rely on. Deep packet
inspection (DPI) may, however, identify and block
even these.
○​ To get around censorship and combat that, Tor
provides pluggable transports like obfs4, which trick
DPI systems by making Tor traffic appear to be
random data. Even then, advanced censorship systems
like China's Great Firewall are able to identify and
block obfs4.
○​ To overcome that, users need to request private
(unlisted) obfs4 bridges that are distributed through
Tor’s BridgeDB service or email.
■​ Tor's BridgeDB service (site may be blocked
so email option might be more reliable)
■​ Send an email to: bridges@torproject.org
●​ Subject line and body: Write “get
transport obfs4”
●​ Important: You must send the email
using a Gmail address. (Other email
providers may be blocked or rejected.)
■​ To configure, open Tor and click “Configure
Connection…” rather than “Connect”. Then,
paste the bridge lines (Keep switching bridges
regularly if they stop working or get blocked).

○​ An NGO employee in Beijing, for instance, can
manually configure Tor with a custom obfs4 bridge to
avoid the Great Firewall's detection when attempting to
access a restricted international human rights website.
This enables safe cooperation with partners overseas,
advocacy resources, and ongoing access to outside
news.
●​ Identity protection through onion services:
○​ Activists and whistleblowers at risk of arrest or
retaliation can use onion services to host or access
content without revealing their location. For example,
an NGO that documents military abuses in Myanmar,
for example, can create a.onion site to safely collect
civilian testimony, protecting both sides from IP
monitoring and domain takedowns.
○​ Tor encrypts data and anonymizes its path, making it
more difficult for authoritarian governments to track
down communications or determine who is accessing
what in monitored situations. For CSOs working in
nations like Iran, where ISPs are obligated to monitor
traffic and report suspected behavior, this is very
helpful. Through onion services, Tor can allow these
organizations to securely communicate encrypted
emails, share documents, and use prohibited programs
like Signal or ProtonMail.
●​ It is also recommended to use a working VPN (if not illegal in
the country) before starting the Tor browser to make it more
difficult for firewalls to detect and block Tor.
●​ If obfs4 bridge does not work, try Snowflake (WebRTC-based
Transport) or Meek (Cloud-based Transport) bridges as well.
○​ WebRTC technology is more resistant to blocking than
other transports.
○​ Cloud-based transport is hard to block because it
disguises Tor traffic as common HTTPS traffic to
well-known cloud providers, such as Google or
Amazon Web Services and can be a very effective
option in regions with advanced censorship techniques.
○​ If these still do not work, you may need to set up your
Tor bridge if you have access to a server outside the
country using Tor’s official bridge setup guide.

