# CPU Ray Tracer

A community project for learning graphics programming by building CPU-based ray tracers. A ray tracer creates images by simulating how light travels through a scene.

Everyone builds their own implementation in a programming language of their choice, shares their progress, and learns from others.

## Getting started

You don't need previous graphics programming experience. Basic programming skills and some familiarity with vectors and linear algebra will help.

We follow the [Ray Tracing in One Weekend](https://raytracing.github.io/) book series in order, one chapter at a time.

1. [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html)
2. [Ray Tracing: The Next Week](https://raytracing.github.io/books/RayTracingTheNextWeek.html)
3. [Ray Tracing: The Rest of Your Life](https://raytracing.github.io/books/RayTracingTheRestOfYourLife.html)

For additional learning resources, check out [Awesome Graphics](https://nira-community.github.io/awesome-graphics/).

## Contribution rules

Start with the [fork and setup guide](CONTRIBUTING.md) or [browse existing implementations](implementations/).

1. **Use your GitHub username and language.** Create a branch named `<username>/<language>` and a folder named `implementations/<username>-<language>/`. For example, use `alice/rust` and `implementations/alice-rust/`.
2. **Keep changes in your folder.** You can organize it however you like. Open an [issue](https://github.com/nira-community/cpu-raytracer/issues) first to suggest changes to shared files or another contributor's work.
3. **Keep your implementation README current.** Include the language and version, build and run commands, and a small sample render. Use a local `.gitignore` to exclude build directories, binaries, and other generated files.
4. **Group changes by milestone.** A chapter or a working feature makes a good pull request. Push follow-up fixes to the same branch while the review is open. After it merges, [sync your fork](CONTRIBUTING.md#5-keep-your-fork-up-to-date) before starting the next milestone.

### Before requesting review

- [ ] Run the commands in your implementation README and check the rendered image.
- [ ] Check the **Files changed** tab for unrelated files or build output.
- [ ] Target `nira-community/cpu-raytracer` on `main`. Give the pull request a specific title such as `alice-rust: add anti-aliasing`.
- [ ] Name the book and chapter, summarize what changed, and explain how to verify it. Attach a small render if the output changed.

## Getting help

All skill levels are welcome. If you get stuck, open a [GitHub issue](https://github.com/nira-community/cpu-raytracer/issues) or visit the [Nira community website](https://nira-community.github.io/web/). Share the book and chapter, what you tried, and what happened. A screenshot or the exact error message can help others reproduce the problem.

## License

[MIT](LICENSE)
