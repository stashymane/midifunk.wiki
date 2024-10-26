
## NOTE: this documentation is slightly outdated
### Check the readme for up-to-date examples

## Adding the dependency ![Version tag](https://img.shields.io/github/v/release/stashymane/midifunk?label=version&sort=semver&style=flat-square)
Releases are available on Maven Central.

### Version catalog
```toml
[versions]
midifunk = "[version]"

[libraries]
midifunk-events = { module = "dev.stashy.midifunk:events", version.ref = "midifunk" }
midifunk-devices = { module = "dev.stashy.midifunk:devices", version.ref = "midifunk" }
```

### build.gradle.kts
```kotlin
implementation("dev.stashy.midifunk:events:x.x.x")
```

## Getting MIDI devices
To list all devices, the Midifunk object has a `list()` function, which, as the base Java MIDI API, contains a collection of objects with properties describing the devices currently attached.
An extension to the descriptors collection that Midifunk also adds is filtering between input and output devices, which both are their own properties.
To get a device from one of these descriptors with Midifunk, you only need to use the `device` property of the descriptor.

```kotlin
val inputDescriptors: List<MidiDevice.Info> = Midifunk.descriptors.inputs //gets all available devices that are inputs
val device: MidiDevice = inputDescriptors[0].device //gets the device associated with the first descriptor
```

## Reading MIDI events
Once you get the MidiDevice, you have access to the `from` observable property, which on subscription gets (or if it does not exist creates) a single (input) receiver that forwards all events to the observable.

> Midifunk uses RxKotlin as a way to work with MIDI events more easily. If you do not understand reactive extensions (observables/subscribe/filter/etc.), you should read [the RxJava wiki][1] first.

```kotlin
Midifunk.descriptors[0].device.from //gets the input observable
    .filter { it is NoteData } //ignores any event that is not a note on or off event
    .subscribe { println("note event received!") } // prints only note events to console
```

## Sending MIDI events
As having output as a stream is not necessary, the `to()` function just transforms the MidiEvent object back to bytes and sends it to the device.
Also, as it does not have a subscribe function, output devices need to be opened manually, unlike input devices.

```kotlin
val event = Midifunk.descriptors.inputs[0].device.from.blockingFirst() //receives the first event from the first input device
Midifunk.descriptors.outputs[0].device.let { //gets the first output device
    it.open() //opening output devices is required!
    it.to(event) //forwards the event to the device
}
```

## Type-safe MIDI events
Instead of working low-level with bytes, Midifunk transforms all MIDI data to objects which do all of this for you. Therefore, instead of having to get the most significant byte of the first data integer to see the message type, you can just check whether the MidiEvent object implements a certain interface (ex. `NoteData` for all note on or off events) and get or set the interface's property for the value.

> To see all objects and their properties, check [the MidiEvent class][2].

```kotlin
if (event is NoteData) { //kotlin smart-casts the inner block, therefore we can straight away use NoteData properties
    println("Note event received: Note is ${event.note}, velocity is ${event.velocity}")
    event.channel = 0 //as notes have channels, NoteData also implements ChannelData
    //doOtherStuff()
}
```

[1]: https://github.com/ReactiveX/RxJava/wiki/How-To-Use-RxJava
[2]: https://github.com/stashymane/midifunk/blob/master/src/main/kotlin/dev/stashy/midifunk/MidiEvent.kt