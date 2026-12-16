# 🔨 Welcome to freva-forge!

> [!NOTE]
> 🚧 **We're just getting started.** freva-forge is still being planned,
> and the tool system behind it is a prototype. Things will change, and
> some links below lead nowhere yet. Ideas and feedback are very
> welcome: [open an issue](https://github.com/freva-forge/.github/issues) 💬


Hi there 👋 This is the home of **community analysis tools** for
[Freva](https://github.com/freva-org/freva-nextgen), the free evaluation
system for climate data. 🌍

Got a script that makes a great plot, computes an index, or turns model
output into something people understand? 🌡️📈 Turn it into a **Freva
tool** and anyone on a Freva server can run it, without installing a
thing. Every run is kept in their history, with its parameters, its
data and its results, so it can be shared and repeated. 🔁

## 🚀 Using a tool

Ask the admins of your Freva server to install it, then:

    freva-client tool list
    freva-client tool run <tool> key=value --follow

Sit back while it runs on the compute/data centre 🧉

## ✨ Sharing your tool

It's easier than you think, and you don't need to be a software engineer:

1. 🍴 Fork [staged-tools](https://github.com/freva-forge/staged-tools).
2. 📁 Copy `tools/example/` to `tools/<your-tool>/` and fill it in.
3. 📬 Open a pull request.

We'll review it 🧐 and once it's merged,
`freva-forge/<your-tool>` is created and it's yours to look after 🎉

## 🤝 Who's behind this

Tools are reviewed by [@freva-forge/admins](https://github.com/orgs/freva-forge/teams/admins),
climate scientists and engineers who'd love to see what you've built. 💚
