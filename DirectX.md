# Overview
**What is DirectX and why do we need it?**

[2]DirectX is a set of low-level Application Programming Interfaces (APIs) that provides Windows programs with high-performance hardware-accelerated multimedia support. DirectX enables the program to easily determine the hardware capabilities of your computer, and then sets the program parameters to match.

With consoles, developers have one hardware set for each brand (Xbox, PlayStation, Nintendo): one processor, one graphics chip, predetermined memory, input options and other standard hardware components.

For the PC, however, game developers face an infinite number of hardware configurations. Getting games to work correctly over a vast universe of graphics cards, motherboards and so on seems like pulling a rabbit out of a magician's hat.

This is why, based on what's been whispered over the last decade, developers have swarmed around the consoles: they have decent hardware on the cheap, piracy is low and developers virtually have direct access to the hardware components when programming their software.

This latter feature is key, as developers can squeeze every ounce of performance out of hardware as well as take advantage of built-in component features. This is why Microsoft's DirectX is so important for PC gaming.


![](https://www.windowslatest.com/wp-content/uploads/2017/10/Direct-X-9-Download.jpg)

# Uses
DirectX has many sub-branches that expand into other audio/graphical related software such as Direct2D, audio-related software such as xAudio or even xInput that describes how to use the XInput API to interact with the Xbox 360 Controller when it is connected to a Windows computer. DirectX provides means to display graphics, play sound and even listen to controller inputs to allow the system to access these features without outsourcing from 3rd party developers and provides means to play and develop video games.

# Development Cycle

DirectX has gone through many stages in its iterative cycle, starting from DirectX9 which was created in 2002 and was made to work on Windows XP and this was the first version to include Pixel Shader 2.0. 

Followed by DirectX 10 which had many sub-versions but included [1]"support for cube map arrays, separate blend modes per-MRT, coverage mask export from a pixel shader, ability to run pixel shader per sample, access to multi-sampled depth buffers". Here is the list for full features included in DirectX10;

https://docs.microsoft.com/en-us/windows/desktop/direct3d10/d3d10-graphics-programming-guide-api-features

Next version was the DirectX 11 which had [1] "GPGPU support (DirectCompute), and Direct3D 11 with tessellation support and improved multi-threading support to assist video game developers in developing games that better utilize multi-core processors". These features could only be used if the compatible hardware is present as some video cards are outdated and don't allow for these features to be supported. Here is the complete list of features for DirectX11:

https://docs.microsoft.com/en-us/windows/desktop/direct3d11/direct3d-11-features

Finally, the latest iteration being the DirectX 12 which started with an [1] "introduction of advanced low-level programming APIs for Direct3D 12 which can reduce driver overhead. Developers are now able to implement their own command lists and buffers to the GPU, allowing for more efficient resource utilization through parallel computation." The main goal of this change was to provide [1] "console-level efficency on phone/tablet and PC" in ways of optimization and making sure that the performance is stable on all platforms. As well as adding Raycast support for cards that are compatible i.e. RTX2080 Ti.



Resources:

https://developer.nvidia.com/directx - Has a lot of articles surrounding DirectX and its use.
[1]https://en.wikipedia.org/wiki/DirectX - who doesn't love wikipedia?
[2]https://www.computerhope.com/jargon/d/directx.htm - What is DirectX?
https://www.quora.com/What-is-directx-and-why-does-my-PC-need-it
https://docs.microsoft.com/en-us/windows/desktop/directx
