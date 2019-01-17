# PulseAudio

## Record Desktop audio and Microphone simultaneously

You need `pavucontrol` and strong nerves.

Load a *null-sink* module via

```
pactl load-module module-null-sink sink_name="<WHAT-YOU-WANT>" sink_properties="device.description='<WHAT-YOU-WANT>'"
```

and replace `<WHAT-YOU-WANT>` with the name you want to give that null-sink.
Remember, that the name must not be taken already. The description comes in
handy when using pavucontrol, since it does not display the sink_name, only
"null-sink" or something like that.

After this, you need as many *loopback* modules as you have audio sources.

```
pactl load-module module-loopback
```

After that, you open pavucontrol and go to the *playback* tab. Set both
loopback devices to listen on the null-sink, you just created.

In the *recording* tab, set each loopback device to the desired audio source
and you're done.

If you like to run something like ffmpeg and capture your your screen along
with this newly created audio-source, make sure, in the recording tab you
choose the correct audio source for the recording process.

If you're done, you can unload the module again with

```
pactl unload-module <MODULE-NAME>
```

In my case, using `zsh` hitting the `tab`-key twice will list all currently
loaded modules.
