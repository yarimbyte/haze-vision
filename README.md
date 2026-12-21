# 👁️ haze-vision

[🇹🇷 Türkçe](docs/README.tr.md)

Recognises the people you register from a camera, on your own computer.

> 🚧 **In progress: there is no code here yet.** A first version already runs in our own setup; we are turning it into
> something you can install.

## Is it for you?

- You want your assistant to greet you by name
- You want the door or desk camera to tell family from strangers
- You are learning how face matching works, on your own data

## What it will look like

```text
known face     ->  "Welcome home, Ayşe."
unknown face   ->  "Somebody I do not know."
```

This is what our own assistant sees through its camera today. It looks at its own face on the case screen and says
"Tanımıyorum", I do not know this one.

<img src="docs/images/unknown-face.jpg" width="480" alt="A camera frame: the face on the screen of a computer case is framed and labelled as unknown, in Turkish">

## How it will behave

- Opens only the camera you allow, and stops when you withdraw the permission.
- Does not guess: a face it is not sure about stays unknown.
- Images and face records stay on your device.

Built with: Python

The code and an installation guide will arrive together. Have a case it should cover? Open an issue, in
English or Turkish.

## License

[Apache License 2.0](LICENSE)

More projects and videos: [yarimbyte](https://github.com/yarimbyte) · [YouTube](https://www.youtube.com/@yarimbyte) · [Instagram](https://www.instagram.com/yarimbyte)
