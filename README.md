# Counter example

Simple counter example, with tests, to help get started with Crux.

This is a stripped down version of the official Crux [counter] example.

[counter]: https://github.com/redbadger/crux/tree/master/examples/counter

The `shared` directory is a crate that implements the shared Crux core. It defines:

- `Event` enumerates *inputs* to the application
- `Effect` enumerates *outputs* of the application
- `Model` holds the *state* of the application
- `ViewModel` holds a *representation* of the application state
- `App` code to coordinate all of the above

The `web` crate is a sample *shell* that uses Leptos to host the app in a web browser. The `cli` crate is a command-line shell for the same core. See the official examples for shells targeting various other platforms, including iOS/macOS using SwiftUI and Android using Kotlin.

To run the test suite:

```sh
cargo test
```

To start the dev server (requires [Trunk] and [just]):

```sh
just dev
```

[Trunk]: https://trunkrs.dev/
[just]: https://just.systems/

## Publishing your own copy

Fork this repository on GitHub. In your fork, open Settings → Pages and set the source under "Build and deployment" to "GitHub Actions". GitHub disables workflows on new forks, so open the Actions tab and click "I understand my workflows, go ahead and enable them". Then push a change to `main`, or run the "Deploy to GitHub Pages" workflow by hand from the Actions tab. When the run finishes, your site is at `https://<user>.github.io/<repo>/`.
