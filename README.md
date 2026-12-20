# awesome-threejs

Three.js resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [threejs.org/docs](https://threejs.org/docs/)
- [threejs.org/examples](https://threejs.org/examples/)
- [threejs.org/editor](https://threejs.org/editor/)
- [mrdoob/three.js](https://github.com/mrdoob/three.js)

## Practical comparison

Display a rotating model, resize the viewport and dispose resources on unmount. Confirm camera aspect and memory use.

Compare shared geometries with one geometry allocation per instance.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
