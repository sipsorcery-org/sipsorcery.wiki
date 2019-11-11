<p>The number of SIP related standards is enormous and growing. Some are useful, some are stupid, some are redundant and some never catch on. There is even an RFC to keep track of the SIP RFC's and it does a good job <a href="http://tools.ietf.org/html/rfc5411">A Hitchhiker's Guide to the Session Initiation Protocol (SIP)</a> although by its nature it was out of date as soon as it was written (for example the protocol in the document as <a href="#OUTBOUND">OUTBOUND</a> has since been allocated as RFC 5626) . The current state of SIP related standards is available on the <a href="http://tools.ietf.org/wg/sip/">IETF SIP Working Group home status page</a> and a normative list of SIP related parameters; which includes things like headers, options tages etc; is available <a href="http://www.iana.org/assignments/sip-parameters">IANA SIP Parameters</a>. Some good examples of SIP protocol usage are documented in <a href="http://tools.ietf.org/html/rfc5359">Session Initiation Protocol Service Examples</a> (<strong>RFC5359</strong>) and also at the industry sponsored portal <a href="https://www.tech-invite.com/3m0/tinv-3gpp-ti+.html">http://www.tech-invite.com/</a>.<br /><br />This project makes an attempt to implement the core <a href="http://tools.ietf.org/html/rfc3261">SIP: Session Initiation Protocol</a> standard and also a number of related standards. This page lists the SIP related standards that are relevant to the project and the implementation effort or lack thereof for each one.</p>
<ul>
<li><strong>RFC 3261</strong> <a href="http://tools.ietf.org/html/rfc3261">SIP: Session Initiation Protocol</a> the core SIP protocol. The project seeks to fully implement the protocol described in this document. <strong>The implementation effort is estimated as 90% complete</strong>.</li>
</ul>
<ul>
<li><strong>RFC 3262</strong> <a href="http://tools.ietf.org/html/rfc3262">Reliability of Provisional Responses in the Session Initiation Protocol (SIP)</a> documents the use of the SIP final response reliability mechanism for provisional responses. Observations from the field with the mysipswitch and sipsorcery services have not demonstrated a need for this functionality. <strong>No attempt will be made to implement it</strong>.</li>
</ul>
<ul>
<li><strong>RFC 3263</strong> <a href="http://tools.ietf.org/html/rfc3263">Session Initiation Protocol (SIP): Locating SIP Servers</a> documents the mechanisms recommended to use DNS to locate SIP servers: utilises NAPTR, SRV and A records. The project seeks to fully implement the protocol described in this document. <strong>The implementation effort is estimated as 90% complete</strong>.</li>
</ul>
<ul>
<li><strong>RFC 3264</strong> <a href="http://tools.ietf.org/html/rfc3264">An Offer/Answer Model with the Session Description Protocol (SDP)</a> and <a href="http://tools.ietf.org/html/rfc4566">SDP: Session Description Protocol</a> (<strong>RFC 4566</strong>) documents the format of the payload a SIP INVITE typically uses to establish a session or call. Since this project does not handle media <strong>only a rudimentary understanding of SDP packets is required</strong>, the only operation regularly carried out on an SDP packet is to substitute private IP addresses. <strong>The implementation effort is estimated as 20% complete</strong>.</li>
</ul>
<ul>
<li><a name="SIPEvents"></a><strong>RFC 3265</strong> <a href="http://tools.ietf.org/html/rfc3265">Session Initiation Protocol (SIP)-Specific Event Notification</a> specifys a SIP event methodology to allow clients to subscribe to notifications for things like presence or dialog state. Event packages are listed at <a href="http://www.iana.org/assignments/sip-events">http://www.iana.org/assignments/sip-events</a>. The project aims to fully implement the protocol described in this document. <strong>The implementation effort is estimated as 80% complete</strong>.
<ul>
<li><strong>RFC 3842</strong> <a href="http://tools.ietf.org/html/rfc3842">A Message Summary and Message Waiting Indication Event Package for the Session Initiation Protocol (SIP)</a> message-summary event package, aka message waiting indicator (MWI),</li>
<li><strong>RFC 3856</strong> <a href="http://tools.ietf.org/html/rfc3856">A Presence Event Package for the Session Initiation Protocol (SIP)</a> presence event package. Utilises PIDF payloads <strong>RFC 3863</strong> <a href="http://tools.ietf.org/html/rfc3863">Presence Information Data Format (PIDF)</a>,</li>
<li><strong>RFC 4235</strong> <a href="http://tools.ietf.org/html/rfc4235">An INVITE-Initiated Dialog Event Package for the Session Initiation Protocol (SIP)</a> dialog event package. <strong>The implementation effort is estimated as 80% complete</strong>,</li>
</ul>
</li>
</ul>
<ul>
<li><strong>RFC 3489</strong> <a href="http://tools.ietf.org/html/rfc3489">STUN - Simple Traversal of User Datagram Protocol (UDP) Through Network Address Translators (NATs)</a> documents a general purpose mechanism that allows client applications behind NATs to learn their public IP address. Note that this RFC has been obsoleted by <a href="#STUNv2">STUNv2</a>. The project aims to fully implement the protocol described in this document. <strong>The implementation effort is estimated as 80% complete</strong>.</li>
</ul>
<ul>
<li><a name="REFER"></a><strong>RFC 3515</strong> <a href="http://tools.ietf.org/html/rfc3515">The Session Initiation Protocol (SIP) Refer Method</a> documents a SIP REFER method enhancement that's used to facilitate blind and attended transfers for SIP calls. The project aims to fully implement the protocol described in this document. <strong>The implementation effort is estimated as 80% complete</strong>.</li>
</ul>
<ul>
<li><strong>RFC 3550</strong> <a href="http://tools.ietf.org/html/rfc3550">RTP: A Transport Protocol for Real-Time Applications</a> documents the protocols used for transporting media payloads and for reporting quality metrics on the transmission of the media. Similarly to SDP this project <strong>does not handle media and only a rudimentary understanding of RTP and RTCP packets is required</strong>. <strong>The implementation effort is estimated as 40% complete</strong>.</li>
</ul>
<ul>
<li><strong>RFC 3581</strong> <a href="http://tools.ietf.org/html/rfc3581">An Extension to the Session Initiation Protocol (SIP) for Symmetric Response Routing</a> documents the use of the rport parameter on Via branches, it's not really possible to do without this when using SIP on the internet and it should have been part of the main standard. <strong>The implementation effort is complete</strong>.</li>
</ul>
<ul>
<li><strong>RFC 4488</strong> <a href="http://tools.ietf.org/html/rfc4488">Suppression of Session Initiation Protocol (SIP) REFER Method Implicit Subscription</a> documents a modification to the <a href="#REFER">SIP REFER RFC</a> that allows the implicit SIP event subscription to be cancelled. The project aims to fully implement the protocol described in this document. <strong>The implementation effort is estimated as 80% complete</strong>.</li>
</ul>
<ul>
<li><a name="ICE"></a> <strong>RFC 5245</strong> <a href="http://tools.ietf.org/html/rfc5245">Interactive Connectivity Establishment (ICE): A Protocol for Network Address Translator (NAT) Traversal for Offer/Answer Protocols</a> bundles up a number of NAT handling mechanisms in an attempt to provide a reliable way to handle SIP (and other media session establishments) through NAT.</li>
</ul>
<ul>
<li><strong>RFC 5367</strong> <a href="http://tools.ietf.org/html/rfc5367">Subscriptions to Request-Contained Resource Lists in the Session Initiation Protocol (SIP)</a> extends <a href="#SIPEvents">SIP Event Notifications</a> (<strong>RFC 3265</strong>) to allow a single request to subscribe to a list of resources rather than only a single one. The project aims to fully implement the protocol described in this document. <strong>The implementation effort has not started</strong>.</li>
</ul>
<ul>
<li><a name="STUNv2"></a><strong>RFC 5389</strong> <a href="http://tools.ietf.org/html/rfc5389">Session Traversal Utilities for NAT (STUN)</a>.</li>
</ul>
<ul>
<li><a name="OUTBOUND"></a><strong>RFC 5626</strong> <a href="http://tools.ietf.org/html/rfc5626">Managing Client-Initiated Connections in the Session Initiation Protocol (SIP)</a> documents the re-use of connections established by registrations for subsequent call requests along with some NAT keep-alive mechanisms. Equivalent but simpler procedures are already in use by this project and other user agents, it's unlikely this standard will get much traction. <strong>At the time of writing no effort will be made to implement the protocol in this document</strong>.</li>
</ul>
<p><br /><br /><br /><br /></p>