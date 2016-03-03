This example is based on the WIKI entry found here https://github.com/etrepat/baum/wiki/Example:-Products-and-categories but without the use of a pivot table. A product can just have one category. 

Please note that this example is only for explanatory purposes. It works, but
it may (with some probability) *not be* the most optimal nor the most adequate
solution for your particular usecase.

## Schema specification

We'll start by defining a *minimal* schema. Theory tells us that in order to
build an N-M relationship between 2 entities we are going to need 2 tables.

In our case: One for categories and one for products.

We'll create first our sample `products` table:

```php
Schema::create('products', function(Blueprint $t) {
  $t->increments('id');

  // Some product fields
  $t->string('title', 255);

  // ... any other fields

  // Relationship field
  $t->integer('category_id');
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

Having our minimal schema in place, now we can move on to implement our Eloquent
models.

## Model definition

### One To Many
We are going to need a `Category` and a `Product` model. We'll start with the
minimal implementation possible relating the two models and build from that.

Let's start by defining our `Product` model with a `belongsTo` relation:

```php
use Illuminate\Database\Eloquent\Model;

class Product extends Model {

  protected $table = 'products';

  public function categories() {
    return $this->belongsTo('Category');
  }

}
```

Now we define a `hasMany` relationship with the `Category` model.

```php
use Baum\Node;

class Category extends Node {

  protected $table = 'categories';

  public function products() {
    return $this->hasMany('Product');
  }

}
```

## Associating products with a category

Associating products with categories is accomplished via the usual Eloquent
relation facilities.

For example, to associate a particular product with a category:

```php
$category = Category::roots()->first();

$product = Product::find(5);

$product->categories()->save($category);
```

Please refer to the [official documentation](http://laravel.com/docs/eloquent#inserting-related-models).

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
            ->where('category_id', $categoryIds);
}
```

Our `Product` model, extended with the previous *model scope* may now look
similar to the following snippet:

```php
use Illuminate\Database\Eloquent\Model;

class Product extends Model {

  protected $table = 'products';

  public function categories() {
    return $this->belongsTo('Category');
  }

  public function scopeCategorized($query, Category $category=null) {
    if ( is_null($category) ) return $query->with('categories');

        $categoryIds = $category->getDescendantsAndSelf()->lists('id');

        return $query->with('categories')
            ->where('category_id', $categoryIds);

}
```

Finally, to retrieve the products *under* some category:

```php
$category = Category::roots()->first();

$products = Product::categorized($category)->get();
// <= Illuminate\Collection holding all products under $category
```