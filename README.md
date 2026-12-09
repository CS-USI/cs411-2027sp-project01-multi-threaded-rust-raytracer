# CS411 Spring 2027 · Project 1: Multithreaded Rust Raytracer

The included sequential raytracer and fixed scene are complete. Implement the TODOs in `src/renderer.rs` and `src/worker.rs` to render exclusive row bands concurrently, then assemble them in image order. Read the included project handout before coding.

```sh
cargo test --release
cargo run --release
```

The unchanged starter compiles, but parallel tests fail at intentional TODOs. The completed binary checks each image against the sequential reference, prints median timings for 1/2/4/8 workers, and writes `render.png`.

## Getting your own copy

Make your own copy with **Use this template** (create it under your own account), clone it, and do all your work there. Before you push, run `git remote -v` and make sure `origin` is your repo, not this one.

No template button? Create an empty repo on your account and run:

```sh
git clone https://github.com/CS-USI/cs411-2027sp-project01-multi-threaded-rust-raytracer.git
cd cs411-2027sp-project01-multi-threaded-rust-raytracer
git remote rename origin upstream
git remote add origin <your-empty-repo-url>
git push -u origin HEAD
```

Submit your repo URL and everything the handout asks for on Blackboard.

