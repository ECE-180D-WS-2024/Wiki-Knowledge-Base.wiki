# Introduction
Spatial audio defines the digital technique in which audio signals are processed in a way so that sounds have the illusion of coming from specific locations and directions relative to a user. It is often used in the context of furthering defining the immersion of a user, whether it be in music, a video game, or in a movie theater. In this article, a basic introduction to the mathematical foundations of spatial audio is presented to the reader before providing a brief tutorial using Pyroomacoustics, a popular python signal processing module, to create a virtual room, adding directionality to both audio sources as well as microphones.

# Background
The key component in understanding the foundations of spatial audio relies on the how timing and frequency changes in real space affect your auditory processing. To convert an ordinary audio signal into one that can be registered into a 3 virtualized 3-dimensional space, there are two main techniques to create this affect: shifting the signal by a specific amount of time, and modifying the amplitude of the frequency according to angle and direction of the source. Together, these two techniques comprise the “Head Related Transfer Function”, or HRTF for short. The HRTF is the acoustic transfer function used to map a sound source to the ear canal of a listener without taking into consideration any interference from the room or objects held within the room of the listener. HRTF’s are highly idiosyncratic as it is dependent on physiological factors such as the reverberation properties of the listener’s head shape, pinna (the visible part of an ear), and torso. As a result measuring the exact HRTF for a user is an extremely tedious and lengthy process, requiring experimentation by recording and testing impulse responses to characterize the system. An example of the general measurement process is shown below in Figure 1:

![image](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/68759358/b10ee8df-3875-42e4-b43e-bd15fd315f51)

Figure 1: HRTF Measurement Setup

In the context of Pyroomacoustics, when creating a virtualized room, the module initializes artificial room impulse responses (RIR) between the audio source and microphone of the listener, simulating the real world physics of a generic HRTF. Once the impulse responses have been created, the source audio sample is convolved with the RIRs respective to the location of the listener in the virtualized room.

# Pyroomacoustics Basic Tutorial
The first step in setting up the program would be to run:


    pip install pyroomacoustics

Next, to set up a virtualized room in the shape of a shoebox we can use the following code, which defines a 9m x 7.5m x 3.5m room and utilizes Sabine’s formula () to determine the wall energy absorption and maximum order of the image source model to achieve a goal reverberation time:


    import pyroomacoustics as pra

    # The desired reverberation time and dimensions of the room
    rt60 = 0.5  # seconds
    room_dim = [9, 7.5, 3.5]  # meters

    # We invert Sabine's formula to obtain the parameters for the ISM simulator
    e_absorption, max_order = pra.inverse_sabine(rt60, room_dim)

    # Create the room
    room = pra.ShoeBox(
        room_dim, fs=16000, materials=pra.Material(e_absorption), max_order=max_order
    )

Following this, to add an audio source and microphone (listener) to the virtualized room environment, we can simply use the built in methods (.add_source and .add_microphone_array) of pra.ShoeBox. These two methods take in coordinates (or a list of coordinates) in the form of lists as their main arguments:


    # import a mono wavfile as the source signal
    # the sampling frequency should match that of the room
    from scipy.io import wavfile
    _, audio = wavfile.read('speech.wav')

    # place the source in the room
    room.add_source([2.5, 3.73, 1.76], signal=audio, delay=1.3)

    # define the locations of the microphones
    import numpy as np
    mic_locs = np.c_[
        [6.3, 4.87, 1.2],  # mic 1
        [6.3, 4.93, 1.2],  # mic 2
    ]

    # finally place the array in the room
    room.add_microphone_array(mic_locs)

To add a direction for a microphone or an audio source, a pyroomacoustics.directivities.Directivity object must first be initialized, then it can be added to the initialization of the microphone as a second argument:


    # create directivity object
    from pyroomacoustics.directivities import (
        DirectivityPattern,
        DirectionVector,
        CardioidFamily,
    )
    dir_obj = CardioidFamily(
        orientation=DirectionVector(azimuth=90, colatitude=15, degrees=True),
        pattern_enum=DirectivityPattern.HYPERCARDIOID,
    )

    # place the source in the room
    room.add_source(position=[2.5, 3.73, 1.76], directivity=dir_obj)

    # place the microphone in the room
    room.add_microphone(loc=[2.5, 5, 1.76], directivity=dir_obj)

Finally, to create the RIRs and convolve the audio signals against the RIR the room.computer_rir() method must be used alongside room.simulate().

    room.compute_rir()

    # plot the RIR between mic 1 and source 0
    import matplotlib.pyplot as plt
    plt.plot(room.rir[1][0])
    plt.show()

    room.simulate()

    # plot signal at microphone 1
    plt.plot(room.mic_array.signals[1,:])

# Sources

https://www.quora.com/Audiophiles-How-does-spatial-audio-work

https://www.highfidelity.com/blog/what-is-spatial-audio?utm_campaign=Jan%202021%20-%20Spatial%20Audio%20API&utm_source=twitter&utm_medium=social 

https://en.wikipedia.org/wiki/Head-related_transfer_function

https://pyroomacoustics.readthedocs.io/en/pypi-release/pyroomacoustics.room.html

https://www.mdpi.com/2076-3417/10/14/5014