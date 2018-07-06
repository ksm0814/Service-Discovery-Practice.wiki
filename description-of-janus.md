Janus

Janus is a C-based RTP bridge for WebRTC. The following are the components that you’ll need to implement:

RTP generator
Janus server
Webpage that displays the video using Janus’ relatively-simple javascript library
STUN/TURN server (this is optional during development, and there’s a default one configured).
For our example, we’ll do exactly what they’ve already provided the groundwork for:

Use the provided script to invoke GStreamer 1.0 to generate an audio and video test-pattern, encode it to RTP-wrapped VP8-encoded video and Opus-encoded audio, and send it via UDP to the IP/port that the Janus server will be listening to.
Use the default config and certificates provided in the Janus source-code to retransmit the RTP data as a WebRTC peer.
Use the provided test-webpage to engage the Janus server using the Janus Javascript library