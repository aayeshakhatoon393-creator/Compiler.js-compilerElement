# Compiler.js-compilerElement
case "text":
  return `
<p class="adaptml-text">
  ${this.compileChildren(node.children)}
</p>
`;

case "button":
  return `
<button
  id="${this.escapeHTML(
    node.attributes.id || ""
  )}"
  class="adaptml-button"
  data-action="${this.escapeHTML(
    node.attributes.action || ""
  )}"
>
  ${this.compileChildren(node.children)}
</button>
`;

case "card":
  return `
<div class="adaptml-card">
  ${this.compileChildren(node.children)}
</div>
`;

case "link":
  return `
<a
  href="${this.escapeHTML(
    node.attributes.href || "#"
  )}"
>
  ${this.compileChildren(node.children)}
</a>
`;
