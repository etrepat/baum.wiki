This example intends to show an example of how to use Baum to implement and work
with an **N-M** *product <-> category* relation.

Please note that this example is only for explanatory purposes. It works, but
it may (with some probability) *not be* the most optimal nor the most adequate
solution for your particular usecase.

## Schema specification

We'll start by defining a *minimal* schema. Theory tells us that in order to
build an N-M relationship between 2 entities we are going to need 3 tables.

In our case: One for categories, one for products and the last one which will
hold the relationship between products and categories.

We'll create first our sample `products` table:

```php
Schema::create('products', function(Blueprint $t) {
  $t->increments('id');

  // Some product fields
  $t->string('title', 255);

  // ... any other fields
});
```

Then, we are going to need our `categories` table:

```php
Schema::create('categories', function(Blueprint $t) {
  $t->increments('id');

  // Nested Set related fields
  $t->integer('parent_id')->nullable();
  $t->integer('lft')->nullable();
  $t->integer('rgt')->nullable();
  $t->integer('depth')->nullable();

  // ... other fields which may feel suitable

  // Indexes
  $t->index('parent_id');
  $t->index('lft');
  $t->index('rgt');
});
```

Nothing specially fancy in this one. The nested set related fields (needed for
Baum to work), any fields necessary for your use case and some indexes.

Indexing the `lft` and `rgt` columns is usually a good idea because they're
heavily used by the Nested Set algorithms internally. Particularly, the `rgt`
column is used on every insertion to look for an appropiate position for the
new node.

Finally, our `products_categories` which will *"link"* our products with our
categories:

```php
Schema::create('products_categories', function(Blueprint $t) {
  $t->integer('product_id');
  $t->integer('category_id');

  $t->primary(['product_id', 'category_id']);
});
```

We don't need an auto-incremental `id` column on this table as in this example
we are not going to access this table directly.

Having our minimal schema in place, now we can move on to implement our Eloquent
models.

## Model definition

We are going to need a `Category` and a `Product` model. We'll start with the
minimal implementation possible relating the two models and build from that.

Let's start by defining our `Product` model:

```php
use Illuminate\Database\Eloquent\Model;

class Product extends Model {

  protected $table = 'products';

  public function categories() {
    return $this->belongsToMany('Category', 'products_categories');
  }

}
```

Note how we define a `belongsToMany` relationship with the `Category` model
*through* the `products_categories` table.

In a similar fashion our `Category` model should look similar to the following:

```php
use Baum\Node;

class Category extends Node {

  protected $table = 'categories';

  public function products() {
    return $this->belongsToMany('Product', 'products_categories');
  }

}
```

In the same way as with the `Product` model, we define here a `belongsToMany`
relation to our `Product` model *through* the `products_categories` table.

Having both of this models *as they are* we can now start working with them.
Eloquent will figure the column names for us and will allow us to insert rows
*inside* the `products_categories` table via the `belongsToMany` relation.

## Associating products with categories or vice-versa

Associating products with categories is accomplished via the usual Eloquent
relation facilities.

For example, to associate a particular product with a category:

```php
$category = Category::roots()->first();

$product = Product::find(5);

$product->categories()->attach($category);
```

Similarly, to de-associate (detach) a product from a category:

```php
$product->categories()->detach($category);
```

If we wanted to attach several products to a particular category at once we
could use Eloquent's `sync` method:

```php
$category = Category::roots()->first();

// get the product id's
$products = Product::where( ... )->lists('id');

// sync the products inside the categoy with those selected previously
$category->products()->sync($products);
```

Take into account that because of the inner workings of the `sync` method, it
will also de-associate (detach) all the products which are not in the previous
array of `id`s.

Note that you may work with these relations from **both** directions because
it is a many-to-many relationship.

Please refer to the [official documentation](http://laravel.com/docs/eloquent#inserting-related-models)
for more information on how to work with a many-to-many relation in Eloquent.

## Getting the products beneath a particular category

Now that we have the schema, models and seeded some product and category
relations it's time for us to perform some querying.

Imagine we wanted to query all the products *beneath* (inside a category and
any of its descendants) a particular category. To tackle this situation, in this
example we'll extend our product model to include the `categorized` *model scope*
in which we will pass a `Category` instance and it will perform the needed
querying for us.

A possible implementation for the `categorized` model scope may look something
like:

```php
public function scopeCategorized($query, Category $category=null) {
  if ( is_null($category) ) return $query->with('categories');

  $categoryIds = $category->getDescendantsAndSelf()->lists('id');

  return $query->with('categories')
    ->join('products_categories', 'products_categories.product_id', '=', 'products.id')
    ->whereIn('products_categories.category_id', $categoryIds);
}
```

In this method, if a `Category` instance is supplied, we:

1. Get the supplied `Category` id and all of its descendants ids.
2. Add a `join` clause to our query to include the `products_categories` table,
joining by `product_id`.
3. Use the obtained ids list to restrict the query further and return.

This method also eager-loads the `categories` relationship for the resulting
products. This may be useful if we plan to access the categories in which each
resulting product is.

Our `Category` model, extended with the previous *model scope* may now look
similar to the following snippet:

```php
use Illuminate\Database\Eloquent\Model;

class Product extends Model {

  protected $table = 'products';

  public function categories() {
    return $this->belongsToMany('Category', 'products_categories');
  }

  public function scopeCategorized($query, Category $category=null) {
    if ( is_null($category) ) return $query->with('categories');

    $categoryIds = $category->getDescendantsAndSelf()->lists('id');

    return $query->with('categories')
      ->join('products_categories', 'products_categories.product_id', '=', 'products.id')
      ->whereIn('products_categories.category_id', $categoryIds);
  }

}
```

Finally, to retrieve the products *under* some category:

```php
$category = Category::roots()->first();

$products = Product::categorized($category)->get();
// <= Illuminate\Collection holding all products under $category
```