<h1>Quick Start</h1>
<p>1. Create a new C# Console application in Visual Studio,<br />2. Use the Nuget Package Manager and install the SIPSorcery package,<br />3. Cut and paste in the code below to send a test INVITE request to your SIP phone or softphone.<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: green;">// ============================================================================</span>
<span style="color: green;">// Description:</span>
<span style="color: green;">// This program provides a minimal example of how to use the SIP Sorcery SIP stack</span>
<span style="color: green;">// to initiate a call to an external user agent. The example sets up the SIP transport</span>
<span style="color: green;">// and then fires off an empty INVITE request to the destination SIP user agent. </span>
<span style="color: green;">// No media is negotiated and no incoming SIP requests are handled.</span>
<span style="color: green;">//</span>
<span style="color: green;">// Author(s):</span>
<span style="color: green;">// Aaron Clauson</span>
<span style="color: green;">//</span>
<span style="color: green;">// License: </span>
<span style="color: green;">// This software is licensed under the BSD License http://www.opensource.org/licenses/bsd-license.php</span>
============================================================================

<span style="color: blue;">using</span> System;
<span style="color: blue;">using</span> System.Net;
<span style="color: blue;">using</span> SIPSorcery.SIP;
<span style="color: blue;">using</span> SIPSorcery.SIP.App;
<span style="color: blue;">using</span> SIPSorcery.Sys;

<span style="color: blue;">namespace</span> SIPSorcery.Test
{
    <span style="color: blue;">class</span> Program
    {
        <span style="color: green;">// The SIP stack internals will bubble log messages up. use this delegate to spit them out to the console.</span>
        <span style="color: blue;">private</span> <span style="color: blue;">static</span> SIPMonitorLogDelegate _logDelegate = (evt) =&gt; { <span style="color: blue;">if</span> (evt <span style="color: blue;">is</span> SIPMonitorConsoleEvent) { Console.WriteLine(((SIPMonitorConsoleEvent)evt).ToConsoleString(<span style="color: #a31515;">"*"</span>)); } };

        <span style="color: blue;">static</span> <span style="color: blue;">void</span> Main(<span style="color: blue;">string</span>[] args)
        {
            <span style="color: blue;">try</span>
            {
                Console.WriteLine(<span style="color: #a31515;">"SIPSorcery Example:"</span>);

                <span style="color: green;">// Set up the SIP transport infrastructure.</span>
                SIPTransport sipTransport = <span style="color: blue;">new</span> SIPTransport(SIPDNSManager.ResolveSIPService, <span style="color: blue;">new</span> SIPTransactionEngine());
                SIPUDPChannel udpChannel = <span style="color: blue;">new</span> SIPUDPChannel(<span style="color: blue;">new</span> IPEndPoint(IPAddress.Any, 5060));
                sipTransport.AddSIPChannel(udpChannel);

                <span style="color: green;">// Create a SIP user agent client that can be used to initiate calls to external SIP devices and place a call.</span>
                SIPClientUserAgent uac = <span style="color: blue;">new</span> SIPClientUserAgent(sipTransport, <span style="color: blue;">null</span>, <span style="color: blue;">null</span>, <span style="color: blue;">null</span>, _logDelegate);
                SIPCallDescriptor callDescriptor = <span style="color: blue;">new</span> SIPCallDescriptor(<span style="color: #a31515;">"anonymous"</span>, <span style="color: blue;">null</span>, <span style="color: #a31515;">"sip:anon@10.1.1.15:6060"</span>, <span style="color: #a31515;">"&lt;sip:anon@10.1.1.2&gt;"</span>, <span style="color: blue;">null</span>, <span style="color: blue;">null</span>, <span style="color: blue;">null</span>, <span style="color: blue;">null</span>, SIPCallDirection.Out, <span style="color: #a31515;">"application/sdp"</span>, <span style="color: blue;">null</span>, <span style="color: blue;">null</span>);
                uac.Call(callDescriptor);

                Console.WriteLine(<span style="color: #a31515;">"Hit any key to cancel call..."</span>);
                Console.Read();

                sipTransport.Shutdown();
            }
            <span style="color: blue;">catch</span>(Exception excp)
            {
                Console.WriteLine(<span style="color: #a31515;">"Exception Main. "</span> + excp);
            }
            <span style="color: blue;">finally</span>
            {
                Console.Write(<span style="color: #a31515;">"press any key to exit..."</span>);
                Console.ReadLine();
            }
        }
    }
}
</pre>
</div>