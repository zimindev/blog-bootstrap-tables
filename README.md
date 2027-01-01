# Bootstrap Tables: Beautiful and Readable on a Phone 📊

![Bootstrap Tables: Beautiful and Readable on a Phone](cover.png)

> Tables in Bootstrap 5: stripes, hover, a responsive table, a sticky header, colours with a meaning and a table that becomes cards on a phone.

📖 Read on the blog: [blog.zimin.dev/bootstrap-tables-responsive-striped-sticky-header](https://blog.zimin.dev/bootstrap-tables-responsive-striped-sticky-header/)

▶️ Live demo: [zimindev.github.io/blog-bootstrap-tables](https://zimindev.github.io/blog-bootstrap-tables/)

Hi, friends! Add one class `table`, and a grey table from the nineties looks fine. The hard part is a phone: six columns do not fit in 375 pixels. I will show two ways. In the demo you can also sort: press a heading.

```html
<div class="container py-3">
  <div class="table-responsive">
    <table class="table table-striped table-hover align-middle">
      <caption>Orders of this week</caption>
      <thead class="table-success">
        <tr>
          <th scope="col"><button class="btn btn-sm fw-bold p-0">Plant ↕</button></th>
          <th scope="col" class="text-end"><button class="btn btn-sm fw-bold p-0">Price ↕</button></th>
          <th scope="col">Status</th>
        </tr>
      </thead>
      <tbody>
        <tr><th scope="row">Palm</th><td class="text-end">40</td><td><span class="badge text-bg-success">Paid</span></td></tr>
        <tr><th scope="row">Cactus</th><td class="text-end">9</td><td><span class="badge text-bg-warning">Waiting</span></td></tr>
        <tr><th scope="row">Fern</th><td class="text-end">15</td><td><span class="badge text-bg-danger">Cancelled</span></td></tr>
      </tbody>
    </table>
  </div>
</div>

<script>
  const body = document.querySelector('tbody');

  document.querySelectorAll('thead button').forEach((button, column) => {
    let up = false;
    button.addEventListener('click', () => {
      up = !up;
      const text = (row) => row.cells[column].textContent;
      const rows = [...body.rows].sort((a, b) =>
        text(a).localeCompare(text(b), 'en', { numeric: true }) * (up ? 1 : -1));
      body.append(...rows);
    });
  });
</script>
```

## The classes

- `table`: required, it turns everything on.
- `table-striped`: stripes, `table-hover`: a light under the mouse, `table-bordered`: all borders.
- `table-sm`: less air, good for admin panels.
- `align-middle`: the text in the middle when a row has a picture or a button.
- `table-success`, `table-danger`: a colour for the whole table, a row or a cell.

Numbers are easier to compare when they stand on the right: `text-end`.

## Way 1: scroll the table, not the page

```html
<div class="table-responsive">
  <table class="table">…</table>
</div>

<!-- scroll only on small screens -->
<div class="table-responsive-md">…</div>
```

Without this box a wide table stretches the whole page, and the header moves away too.

One warning: this box cuts everything that goes out of it. A dropdown menu in the last row can be cut. Then tell the menu to count its place from the window:

```html
<button class="btn btn-sm btn-outline-secondary dropdown-toggle" data-bs-toggle="dropdown"
        data-bs-popper-config='{"strategy":"fixed"}' aria-expanded="false">Actions</button>
```

## Way 2: cards on a phone

Every row becomes a small card. Write the name of the column in `data-label`:

```html
<table class="table table-cards">
  <thead><tr><th scope="col">Plant</th><th scope="col">Price</th></tr></thead>
  <tbody>
    <tr><td data-label="Plant">Palm</td><td data-label="Price">$40</td></tr>
  </tbody>
</table>
```

`style.css`:

```css
@media (max-width: 575.98px) {
  .table-cards thead { display: none; }
  .table-cards tr { display: block; margin-bottom: 1rem; border: 1px solid var(--bs-border-color); border-radius: .5rem; }
  .table-cards td { display: flex; justify-content: space-between; gap: 1rem; }
  .table-cards td::before { content: attr(data-label); font-weight: 600; }
}
```

## A header that stays

```html
<div class="overflow-auto" style="max-height: 400px">
  <table class="table mb-0">
    <thead class="sticky-top"><tr><th scope="col">Plant</th></tr></thead>
    <tbody>…</tbody>
  </table>
</div>
```

## For everybody

- Use a table for data, not for the layout of a page.
- `<th scope="col">` and `<th scope="row">` tell a screen reader which heading belongs to a cell.
- `<caption>` is the name of the table. To hide it from eyes, add `visually-hidden`.

## Code examples

The demo is in `index.html`, `style.css` and `script.js`. Bootstrap 5.3.9 is loaded from jsDelivr. All snippets from the article as separate files:

- [01-intro.html](examples/01-intro.html)
- [02-way-1-scroll-the-table-not-the-page.html](examples/02-way-1-scroll-the-table-not-the-page.html)
- [03-way-1-scroll-the-table-not-the-page.html](examples/03-way-1-scroll-the-table-not-the-page.html)
- [04-way-2-cards-on-a-phone.html](examples/04-way-2-cards-on-a-phone.html)
- [05-way-2-cards-on-a-phone.css](examples/05-way-2-cards-on-a-phone.css)
- [06-a-header-that-stays.html](examples/06-a-header-that-stays.html)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
