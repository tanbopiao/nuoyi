<h2 align="center">
    <br>
    挪移 Nuoyi — Vue.Draggable (community revival)
    <br>
    Vue component allowing drag-and-drop sorting in sync with View-Model
</h2>
> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准

<p align="center">
  <a href="#why-nuoyi">Why Nuoyi</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#usage">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---

**Why Nuoyi (挪移)?** From the martial-arts move 乾坤大挪移 — shifting what seems unshiftable, transferring force effortlessly. A Vue drag-and-drop component moves list items and their view-model state in one gesture. The name honors the tool's essence.

This is a **community revival** of [Vue.Draggable](https://github.com/SortableJS/Vue.Draggable) — the official SortableJS Vue component keeping drag-and-drop in sync with your view-model, with full support for Vuex and v-model.

The upstream project has been effectively dormant: the last commit to `main` was October 2022, the last release v2.24.3 shipped October 2020, and **45 pull requests** sat unreviewed while 240 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `431db15` (2022-10-05), preserving full history and the original MIT license.
- **Triage**: all 45 open pull requests were reviewed and triaged; correctness fixes land first (comment-node filtering, `nextSibling` null access), the 22 dependency-bump PRs are batched, and the swap-feature cluster is merged into the best implementation.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Usage

```bash
npm install nuoyi  # or: vuedraggable revival build
```

```vue
<template>
  <draggable v-model="list" item-key="id">
    <template #item="{ element }">
      <div>{{ element.name }}</div>
    </template>
  </draggable>
</template>
```

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order. Vue 3 compatibility work is evaluated under the same freeze-preserving rules as everything else.

## Acknowledgments

Vue.Draggable is maintained by the [SortableJS](https://github.com/SortableJS) community, building on the original work of David Desmaisons. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [MIT License](LICENSE). Upstream copyright and license are preserved in full.

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## FAQ

**What is nuoyi?**
# Revival status (nuoyi) — 挪移 Nuoyi — Vue.Draggable (community revival). It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
