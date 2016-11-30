This was actually contributed by [@parusel](https://github.com/parusel). So all credit and thanks should go to him. I've added his contribution as a wiki entry because I think it may be useful for others.

An usual task with hierarchical structures is to actually show them to users ;). A common approach to this is to implement a simple view helper function to aid in the recursive rendering process.

For example let's use the following rendering helper, which obviously can be extended as you wish (by using presenters, nested partial rendering, etc.) but for the sake of the example let's keep it as simple as possible:

```php
function renderNode($node) {

  $html = '<ul>';

  if( $node->isLeaf() ) {
    $html .= '<li>' . $node->name . '</li>';
  } else {
    $html .= '<li>' . $node->name;

    $html .= '<ul>';
        
    foreach($node->children as $child)
      $html .= renderNode($child);

    $html .= '</ul>';

    $html .= '</li>';
  }

  $html .= '</ul>';

  return $html;
}
```

Then, imagine in your controller the following code:

```php
...
$categories = Category::all()->toHierarchy();
$this->layout->content = View::make('categories.index', ['categories' => $categories]);
```

Finally in an imaginary view you could do something like (you could easily use blade templating @foreach here as well):

```php
...
<ul>
  <?php foreach($categories as $node): ?>
    <?php echo renderNode($node); ?>
  <?php endforeach; ?>
</ul>
...
```

Please note that using `toHierarchy` nests the resulting structure and thus we need to recursively traverse it. Something similar could be accomplished by calling `getImmediateDescendants()` on each node and recursively render them. You could, of course, render a deep structure linearly (as returned by Baum directly) as well.