Rails fast collection rendering

## Pre

In past couple of month I read article [“Avoid Rails When Generating JSON responses with PostgreSQL”](https://dockyard.com/blog/2014/05/27/avoid-rails-when-generating-json-responses-with-postgresql) and became obsessed with collection rendering optimization. I started to experiment with DB facilities. I did crazy mad things trying to reach beyond, for example I rewrite SQL-queue inside my controller to some aggregation Frankenstein-monster-string wich could replace render call, i.e. I did html render inside PostgreSQL. Inspite of its speed I will never do or even think to do it again. Some of the ideas shows interesting results, some of them was just big disappoinments and wasting time. Before you start given longread I must say that **the best way to get perfomance is always to optimize algorithm or data structure**, but if you already did it, lets review what else could be done to trick some perfomance.

# Introduction

After couple years (or even faster) of developing rails application you can reach perfomace plato where standard recipies are already in use. You already knew the words: cache, matroska cache, memcached, dalli and many others, but you still guessing: is this is the top-level of my application perfomance? Can it be faster? If you already won 1s per page, and now struggling against tenth parts of a sec, this is may be the time to read this two part article and may be hit the new level of perfomance. 

If you are using PostgreSQL and rails >= 4.2 you can use gem **nitro_pg_cache**. It implements most of this tricks with the smallest changes of your code. If you not using PostgreSQL you can implement the ideas and test the gained perfomance using your own environment.

## Two ways of speedup

There are two heavy part of page rendering in rails: collection instatination and html rendering. So we have two ways how we will fight for perfomance: avoid instatination and avoid rendering. In first part of this article we will focus on instatination optimization. 


## Howto benchmark

Inside Rails, and ruby, and gems there are many optimisation, and because of it - a careless benchmarking will lead to wrong results. In my opinion there are two ways to do it right: with rehearsal calling **Benchmark.bmbm** and/or using **benchmark-ips gem** also with caution. When I want to be absolutely sure I make layer cake with double set of measuring pieces of code like this:


    Benchmark.bmbm do |bm| 
      bm.report(:test_1) { test_1_code } 
      bm.report(:test_2) { test_2_code } 
      bm.report(:test_1) { test_1_code }
      bm.report(:test_2) { test_2_code }
    end

Try any of your benchmarking test with **bm instead of bmbm and mess with order of tested stuff **to see why you should not trust pure **bm**.
 
When benchmarking don’t forget that Benchmark.ips may run many times and inplace objects will also creates as many times, it’s better just to move all temporary objects in local variables. And **don’t forget to randomize your data! **Using Model.scope.limit(n) without reorder(‘random()’) can give you wrong ideas of your perfomance.

# Part I. Optimizing collection instatination.
## Replace ActiveRecord model “store” with jsonb DB column.

In PostgreSQL 9.4 jsonb type was added. 

If you have some legacy with ‘store’ or ‘serialize’ inside your model you can refactor it to jsonb column. Especially if you need some search or calculations against stored data.
Doing so you will get**: **

- **1.4–1.6 faster **objects instatination. 
- Can be addressed within DB calls using ->>, @> etc. syntax, i.e. **you can calculate, aggregate and so with DB engine**. 


## Joins+select to create virtual attributes instead of includes

Let’s review an example: I have models Purchase, Product, Shipment.  Every product has gross_weight and can be ordered N-times per one purchase. Purchases goes inside a shipments to different locations. Also I have a scopes of shipments for the specified location within specified daterange and I want to know their gross_weights like this:


    # Example for getting all gross_weights for some shipment scope
    Shipment.scope.includes( purchase: :product ).map(&:gross_weight) 

There are couple of ways to calculate gross_weight of a single shipment:


    # the first one, ruby way
    def gross_weight
      purchases.map{|prch| prch.items_count * prch.product.gross_weight }.sum
    end


    # the second one, rails way
    def gross_weight
      purchases.joins(:product).sum( "items_count * products.gross_weight" )
    end

There isn’t any sufficient time difference between them if we use: 


    Shipment.includes( purchase: :product ) 

Yeap we solved N+1 problem for all relations, but we may got ourselves instatination of couple collections. Instead you can **move all to one DB request and use virtual attribute*:**


    # DB way
    Shipment.scope.joins(purchase: :product).select(["shipments.*", "sum(purchases.items_count * products.gross_weight) as gross_weight"]).group("shipments.id")

So you have one DB request and you don’t need instatination of purchases and products collections**, and DB did the math.  

*****There is a fourth way: we can add column gross_weight to Shipment and recalculate it each time something is changed, but this is not the point, the point is: know your DB, know it aggregation capabilities and sometimes it can speedup your code.
**There is actually some problem here in case you are using includes inside your scope, because rails at this moment ignores virtual attributes for this case! This problem can be omitted with [**rails_select_on_includes**](https://github.com/alekseyl/rails_select_on_includes)** gem.**

**Resume: **Moving calculations to DB request and skiping related collections instatinations give the significant speedup, noticeable at **collection html-rendering level.** In my test case** **between 1.7–2.2 times. 


## Calculate collection cache key within DB-request*.

When you are using cache on collections, you can skip collection instatination by creating collection cache_key using DB aggregation capabilities.
If you are using cache on collections you can optimize key generation using DB aggregation. For instance for PostgreSQL code will look something like**: 


    collection.select(['md5(string_agg( id::text||updated_at::text )) as collection_hash'])[0].collection_hash

**Pluses**

- It significally faster. How fast depends on three aspects: quantity of items in collection, included relations and record complexity. 
- Order of records is taken to account
- Code changes is either insignificant or even absent.
- I already create gem for postgresql wich will do everything for you ( pg_cache_key ).

**Minuses**

- You’ll get one additional request to DB on **noncached **collection. 

*It’s mostly related to rails <=4.2, in rails 5 new method for collection key was introduced, but still it’s implementation is far from being perfect, it will drop ALL collections caches ( but not record caches ) when ANY record in table changed. 

**This **is not the exact code** inside of pg_cache_key.

**Benchmarking**
Talking real numbers on real server, within real page on complex collection with a complex relations: smallest collection ( = ten record per page ) complete server render*** goes from ~0.6s+ to ~ 0.5s, 100 records ~ 0.8s/0.5s, 250 ~ 1.1/0.5. **This gives us: 1.2–2.1 **times faster** per page. **If you go from hundred to kilos you will get more speedup bonus, the more complicated includes and records - the more you get from this optimization and vice-versa: small collection or simple models without relations means that bonus becames smaller. 
***Measured with mini-profiler gem

## Partial instatination

Sometimes different actions needs different set of columns per ORM object. You can speedup instatination by creating sets of attributes specific for particular request. You can define scopes with select inside your model. 

**Pluses**

- It **may be** faster. How fast? Highly depends on data structure and ratio of used columns. I started from instantinating 75% of object columns and go to 1 or 2 columns being instantinated. In terms of intstantination results are*: **1.3–4.2 times faster** on simple type columns ( text, string, int, bool etc.), and **1.2–10 times** faster **when you exclude json/jsonb/store instatination. Also all this numbers recieved without any instatination callbacks like **after_find** and so.

**Minuses**

- You need to write additional code, and some times it would be a lots of it.
- If collection is small it can be even slower istead.
- Writing too much of such code will make you sad believe me :)

***Limitation: **If we take total time equal to ( *instatination-time* + *all-other-time* ), than resulting “optimized” time can’t be faster than *all-other-time*, when we just omitting instatination. 
For example if we have istatination time as ‘t’, and total time is 4 times of the instatination time.
 ( i.e. *instatination-time* + *all-other-time = 4*t =>* all-other-time = 3*t ). Than if we speedup instantination by 50% than whole optimization we can get is: (3*t +t)/( 3t + t/2) = 1.14 times faster. OK let’s take the best for us 10 times instatination speedup, total speedup can be: 1.29 times! It’s not that we wanted after week of tuning and optimisation, killing and destroying all the fun of rails!
****10 times is not so real example. ** I take real data table with **one real store **column and add **two test columns** of json and jsonb types, so I have **3 complex type columns**, you can consider this as an artificial **not a real data example.**

**Resume: **Best efforts with smallest amount of struggling may be omiting json columns on some scopes. Also If you have LOTS of time, lots of complex columns that you don’t need everywhere and instatination time matters - you can try it at your risk. 


## Resume of part I

Instantination matters! It can be optimized through DB you can sometimes speedup or even ommit object instatination. But results highly depends on your models architecture, sometimes you can get even slower code.  

Se you in part 2, with introduction to nitro_pg_cache gem, **nitro fast DB cache (faster than memcache!)**, and object - prerendering: **a total solution of first-time render**!


# Part II. Optimizing collection render with ideas of nitro_pg_cache gem.
## Introduction

After optimizing object creation you’ll get yourself new challenge: optimize render! Which brings two major challenges: spedup first render and speed up cache itself. Assume you already use matroska cache and something like memcache/dalli. What else you can do?

## Use collection render not cycles.

Yeah, I know it’s an old gramma advice, but remember: every time you entering “each” cycle in a page rendering a kitten dies. The slowest part of rails request usually is a html rendering, and **the slowest of them all** is rendering partials in cycles. Also RAM is knocked-out when you are using cycles. 

## Breaking out of matroska cache with DB cache

Is DB cache slow? If you using it as general-type cache - may be, but if you use it only for record cache it may outrun memcache!

Lets imagine simple case: rendering index action for products, usual matroska cache look like: 


    #index.html.slim
    -cache [@products, some_key ] do 
      =render 'product', collection: @products, cached: true


    #product.html.slim
    -cache [product, sAme_key] do 
      #do some render

It’s nice idea to cache pieces, and cache them all together, but it has general limitation: any subset of already rendered collection is new piece of big cache, reorder collection - new piece. 

So how we can keep caching and became immune to reordering and subsetting? 

The answer is - move cache to DB! As you may notice in code examples above I specially marked that single item has **same **additional cache-key value as collection does! Otherwise matroska cache will not work correctly.

There are two ways to cache on per record basis in PostgreSQL: foreign relation with additional table of caches and jsonb column in same table. It may be surprising but the choice is not so obvious. Of course it’s looks like foreign relation to caches table is the right way to do it, but I struggle a LOT to make it work with complex collections with relation e.t.c. So for now jsonb column is the final resort which will work always, but I finally did it with foreign cache tables.  

Lets assume we have such structure now:


    # nitro_caches table caches values to nitro_cached_value column
    class Purchase
      has_many :nitro_caches, as: :nitro_cacheable, polymorhic: true
    end

Than **cached collection **rendering will look like this*:


    =purchases.joins(:nitro_caches)
              .select(["nitro_caches.nitro_cached_value"])
              .join('')
              .html_safe

Now we can achieve significant speedup against memcache on subsetting or reordering of cached collection. But PostgreSQL starting 9.0 has string_agg so let’s move all to DB and just get the rendered collection in one SQL-queue!


    =purchases.joins(:nitro_caches)
              .select(["string_agg( nitro_caches.nitro_cached_body, '' ) as collection_render"])[0]
              .collection_render
              .html_safe

This is just an example, you can use this idea and make your own version of DB caching or just use **nitro_pg_cache **and don’t think about all that it does behind the scene.

**Benchmark**
So what bonuses we will have at the end? First, of course, we are practically **immune now to any reordering and subsetting of cached collection**. But bigger advance is string_agg! Now **we escaped all string reallocation and concatenation** as we usually have inside collection rendering. And how much faster it will be? Depends on collection size, nitro_pg_cache is **2-3 times faster** on reordering, subsetting and partially cached collections! It even ~ **1.15 times faster at first render** because of some interesting ideas of a cache algorithm. You can read more about benchmark, algorithms and results at [nitro_pg_cache gem repo](https://github.com/alekseyl/nitro_pg_cache).  **
**
## Record prerendering

As everybody may notice in rails 5 ( and with gem backport_new_renderer in previous rails versions ) you can easily now use renderer outside your controllers. So what’s in it for us?

Using cache means a small and enumerable amount of cache keys per record. It can be combination of flags, some enum e.t.c. If we can describe all keys combinations as an array of arrays than we can do prerender of cache in our models. 

For example lets our user can be just user, admin or moderator like this:


    class User
      enum :role, [:user, :admin, :moderator]
    end

and we cache products collection like this:


    -cache[ products, current_user.try(:role), current_locale ] do

And we have two locales english and russian, than all possible keys combination we can generate with code:


    # nil means current_user is empty i.e. it's a guest 
    keys = [ [:user, :admin, :moderator, nil], [:ru, :en ] ]
    # all combination of keys: 
    all_flatten_keys = keys.pop.product(*keys)
    # [[:ru, :user], [:ru, :admin], [:ru, :moderator], [:ru, nil], [:en, :user], [:en, :admin], [:en, :moderator], [:en, nil]]

Having all the possible keys and partial we can now render them on any Product changes callback! 

It **may** look like this: 


     class Product <ActiveRecord::Base
      after_commit :prerender
      def prerender 
        keys = [ [:user, :admin, :moderator, nil], [:ru, :en ] ]
        keys.pop.product(*keys).each do |lr|
          # lr - locale + role
          ApplicationController.render( 
             assigns: { locals: {product: self, role: lr[1], locale: lr[0]} },
             inline: '<% render partial: "products/product", locals: @locals %>'  ) 
          #of course products/_product.html.slim must start with 
          #-cache[product, ...] do
        end
      end
    end

Prerender option is also a part of **nitro_pg_cache gem**.

**Limitation:  **All combinations of all arrays keys growth exponentialy, so I would not recommend this approach in the case of many combinations, i.e. to much keys combination gives you abnormous prerender.

**Resume: **If the cache has small amount different keys per record, than you can add a prerender and practically never encounter a first-render slowdown. As in case usual cache and in case of **nitro_pg_cache**.
 

## Resume of Part II

There are some interesting results which I got on my way to make my app faster. Some of them I convert to gems. I strongly recommend you my [**pg_cache_key**](https://github.com/alekseyl/pg_cache_key) gem if you are using PostgresSQL as your main DB or the idea in it for those who use other DB-engine, it works simply out of the box bringing you noticeable speedup in rails 4 and more consistent cache_keys for rails 5. If you are struggling against collections rendering and also using PostgreSQL you can try another my gem [**nitro_pg_cache**](https://github.com/alekseyl/nitro_pg_cache). It now at alpha state so be careful - try staging first! 

Thats all for now, happy coding!

