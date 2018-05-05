May 5, 2018

If you can get phones to share state without being connected to the internet, then you can coordinate them on a judges line and let any one or more of them synch up with the rest of the world when they get connected.

It's a sad state of affairs, I'm afraid. State of the art is [SpaceTeam](http://spaceteam.ca/faq/), a multi-player smart phone gaming app. It requires either:

- a WiFi hub that allows multicast (i.e. not a hotspot)
- every device be Android
- every device be iOS
- every device connected to the internet (including wireless)

The middle two are interesting in a sad way. Android and iOS have their separate implementations and protocols for this that don't play together.

- [iOS MultiPeer Connectivity](https://developer.apple.com/documentation/multipeerconnectivity)
- [Android WiFi P2P](https://developer.android.com/guide/topics/connectivity/wifip2p)

There's an outfit "OpenGarden" working on something called [MeshKit](https://www.opengarden.com/meshkit.html) that is completely closed source don't talk to us unless you're a couple million. Shame of them calling themselves "Open" anything. The technology looks to be exactly what is required.

There's a research project in Australia called [Serval](http://www.servalproject.org/) that isn't well enough along, yet.

The current solutions are:
- have the judge station power a proper WiFi hub (the 120volt kind that you have in your house) that everyone can be gotten to connect to, or
- simply have wireless data, which 90% of places do.

My conclusion is to not yet bother with P2P networking. Just ensure that the app will store data when it can't connect and synch-up when it does connect, so that it is resilient to loss of connection. And don't even think of trying it at a contest without good wireless internet.