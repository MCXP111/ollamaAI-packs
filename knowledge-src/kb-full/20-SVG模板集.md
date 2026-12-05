# SVG 模板集

## 基础画布
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 300">
  <rect width="400" height="300" fill="#f7f9fc"/>
  <line x1="0" y1="255" x2="400" y2="255" stroke="#c9d6e8" stroke-width="2"/>
</svg>
```

## 带辐条的轮子
```svg
<g transform="translate(120,215)">
  <circle r="42" fill="none" stroke="#2b3240" stroke-width="4"/>
  <circle r="6" fill="#2b3240"/>
  <line x1="0" y1="-38" x2="0" y2="38" stroke="#2b3240" stroke-width="2"/>
  <line x1="-38" y1="0" x2="38" y2="0" stroke="#2b3240" stroke-width="2"/>
</g>
```

## 建议
- 统一描边色，元素 ≥ 20 个
- 主体居中，留 15% 边距
- 用 <g> 分组便于复用
