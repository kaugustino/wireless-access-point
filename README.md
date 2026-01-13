# Create Wireless Access Point While on Airplane Mode

## Context

It was January 4, 2026, a couple of weeks right after our wedding and Christmas holidays. Bryan and I had roadtripped to spend time with Bryan's family. During that trip, Lauren and David had recommended a recent show that they had binged called The Residence. We watched the first 2 episodes with Chris and Stephen and decided to watch another just us 2 because we had become intrigued. After roadtripping back and packing our checked bags, we headed to the airport and waited for our flight. That was when I had downloaded 2 episodes of The Residence.

Our hope was since the Sony headphones and Airpods were able to Share Audio on the Macbook as Multi-Output Device via the application Audio MIDI Setup, we wanted to screen mirror my phone where the downloaded episodes resided to my Macbook Pro.

2 things pose a challenge. First, Netflix doesn't allow screen mirroring for their media content, which I later learned is due to DRM, digital rights management. And second, screen mirroring was only possible if both devices are on the same network. Unfortunately with Airplane mode, there would be no Wi-Fi to share. We were able to use a cable but... still, I wondered how to set up a local Wi-Fi network without internet access between 2 devices.

## Instructions
*For MacOS*

1. Run these commands in terminal

```
sudo networksetup -createnetworkservice AdHoc lo0
sudo networksetup -setmanual AdHoc 192.168.1.88 255.255.255.255
sudo networksetup -setmanual AdHoc 127.0.0.1 255.255.255.255
```

```
Check the list of network services
networksetup -listallnetworkservices
```

2. Go to Sytem Settings -> General -> Sharing -> Internet Sharing
3. Set "Share connection from" to "AdHoc"
4. Set "To devices using" to "Wifi"
5. Configure the new Wi-Fi network that pops up as a dialogue box

## Remove
**DOES NOT WORK.**

```
You cannot remove AdHoc because there aren't any other network services on Loopback.
** Error: The parameters were not valid.
```

1. Turn off Internet Sharing
2. Run the following command

```
sudo networksetup -removenetworkservice AdHoc
```

## Disable and Restore ping localhost & 127.0.0.1

1. Run the commands

```
sudo networksetup -setnetworkserviceenabled AdHoc off
sudo ifconfig lo0 alias 127.0.0.1 up

ifconfig lo0
```

Disabling AdHoc network removes 127.0.0.1 from the lo0 interface. *Remember to add it back so localhost works properly.*

**lo0** is a virtual interface.
**alias** explictly binds an IP address to the interface.
**127.0.0.1** is the standard IPv4 loopback address known as localhost.
**up** explicitly activates the interface to ensure it is active and ready to handle network traffic.

## Explanation

MacOS provides a feature called Internet Sharing that allows the Macbook to act as a hotspot. Unfortunately, this feature assumes that there is an upstream connection that we want to share (typically Wi-Fi). In order to "trick" the laptop into creating a simple network with no real upstream connection, we use the loopback interface. We create a network service that uses the loopback interface. A network service is a logical network connection that is binded to a hardware port. Internet Sharing will pick up on that new network service as a potential upstream network.

Once Internet Sharing is enabled, the Macbook will become its own access point to its AdHoc network.

An access point is a physical networking device that bridges a wired network to wireless devices, extending the reach of a network.

## Credits

https://apple.stackexchange.com/questions/464557/how-to-create-computer-to-computer-network-on-macos-sonoma-2023
