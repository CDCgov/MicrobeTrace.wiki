[![MicrobeTrace](https://raw.githubusercontent.com/CDCgov/MicrobeTrace/master/img/android-chrome-192x192.png "MicrobeTrace")](https://microbetrace.cdc.gov/MicrobeTrace/)

Here is the fully formatted Markdown file for the **Optimization** guide, with correct indentation and rendering:

# Optimization

## You probably don't need to optimize

Seriously! Take a breath, think about it for a while, go for a walk. MicrobeTrace is already fairly performant thanks to modern browsers and the Angular framework. Premature optimization can waste development time and make your code harder to read.

![Premature Optimization is the Root of All Evil - Don Knuth](https://media.licdn.com/dms/image/C4E12AQEGu74JtFhsow/article-cover_image-shrink_423_752/0?e=1570060800\&v=beta\&t=my5SUt4RLtsAZ0IKl58f-EaiOQi2O2DtrTfNhXF5dYc)

## Why you might need to optimize your code

MicrobeTrace manipulates potentially large datasets. Even though TypeScript compiles to efficient JavaScript, you can still do expensive `O(n^2)` operations if you're not careful. Visualization and filtering logic can become slow with thousands of nodes.

## Start with Benchmarking

Before changing code for speed, measure it. Angular and modern browsers expose high-resolution timers so you can benchmark easily:

```ts
const start = performance.now();
/* Do your thing here */
console.log('Your thing took:', performance.now() - start, 'ms');
```

Run the snippet in the browser or within unit tests to confirm the impact of any optimization.

## Things to Try

### Cache data

Many services expose session data and a temporary store. Repeatedly accessing deep properties in loops is costly. Cache these references outside the loop:

```ts
const nodes = this.commonService.session.data.nodes;
const numNodes = nodes.length;
for (let i = 0; i < numNodes; i++) {
  console.log(nodes[i].id);
}
```

### Avoid unnecessary change detection

Components use `ChangeDetectionStrategy.OnPush` to minimize re-renders. Avoid mutating data that Angular tracks unless absolutely necessary, and use `trackBy` with `*ngFor` when iterating large lists.

### Prefer simple loops over chained functional calls

Functional array helpers (`filter`, `map`, `reduce`) are convenient but may allocate extra arrays. A single `for` loop often performs better in hot code paths.

### Reduce function call overhead

Tight loops should inline simple logic instead of calling small helper functions repeatedly. Fewer stack frames means less work for the browser.

## Last resorts


### Offload heavy work to Web Workers

If the user does not need immediate results, move the computation into a Web Worker using the provided `WorkerComputeService`. This prevents the UI thread from freezing.

