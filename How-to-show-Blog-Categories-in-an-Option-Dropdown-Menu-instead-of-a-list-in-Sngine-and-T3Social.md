## In Sngine the categories get listed as a list which can look awful when having many categories

### Problem
Blog Categories which have no Blog Post assigned still show up in the right sidebar.

This results in empty post pages which are pretty annoying!

Solution would be to show in the right Category field in sidebar right only categories which have been assigned to at least one post.

![Unassigned Blog Categories show in right sidebar](https://user-images.githubusercontent.com/1982011/108853298-227fe880-7619-11eb-8654-a7d59d901cb6.png)

I suggest you integrate a Tag could which shows the 10 most used categories instead and additional a simple option dropdown to list all categories. That way it shows the most used categories but also enabled the user to choose still from other categories and for SEO those options will still help ;-) as they are in source code available which gets read by search engines.

### Solution
You need to change the way the categories show up.

To present them in an option menu replace the existing code start line 107 which lists all categories as a list on the categories page where all articles for one specific category get listed

```
                        <!-- blogs categoris -->
                        <div class="articles-widget-header">
                            <div class="articles-widget-title">{__("Categories")}</div>
                        </div>
                        
                        <ul class="article-categories clearfix">
                            {foreach $blogs_categories as $category}
                                <li>
                                    <a class="article-category" href="{$system['system_url']}/blogs/category/{$category['category_id']}/{$category['category_url']}">
                                        {$category['category_name']}
                                    </a>
                                </li>
                            {/foreach}
                            <li>
                                <a class="article-category" href="{$system['system_url']}/blogs/category/0/Uncategorized">
                                    {__("Uncategorized")}
                                </a>
                            </li>
                        </ul>
                        <!-- blogs categoris -->
```
![Categories list 107](https://user-images.githubusercontent.com/1982011/109313256-966cfb80-787a-11eb-8fa2-2d72cc283f0c.png)

to an option dropdown menu with the linked categories and the one chosen as the selected one and if no article is available it shows "No articles available. Select new Category.

```
                        <!-- blogs categoris -->
                        <div class="articles-widget-header">
                            <div class="articles-widget-title">{__("Categories")}</div>
                        </div>
                        <div>
                            <select class="form-control" name="category" onchange="location = this.value;">
                                <option>{__("No articles available. Select new Category.")}</option>
                                {foreach $blogs_categories as $category}
									<option value="../{$category['category_id']}/{$category['category_url']}" {if $article['article']['category_id'] == $category['category_id']}selected{/if}>{__($category['category_name'])}</option>
                                {/foreach}
                            </select>
                        </div>
                        <!-- blogs categoris -->
```
![Categories options 107](https://user-images.githubusercontent.com/1982011/109313269-98cf5580-787a-11eb-9bfb-224b43ce127c.png)

![Categories Options Category view](https://user-images.githubusercontent.com/1982011/109313275-9a008280-787a-11eb-9999-746a5b823780.png)

![Categories options no articles](https://user-images.githubusercontent.com/1982011/109313279-9b31af80-787a-11eb-9152-7b395c84c22b.png)

and the categories in the single article view sidebar start line 381 (in original unmodified template)

```
                        <!-- blogs categoris -->
                        <div class="articles-widget-header">
                            <div class="articles-widget-title">{__("Categories")}</div>
                        </div>
                        <ul class="article-categories clearfix">
                            {foreach $blogs_categories as $category}
                                <li>
                                    <a class="article-category" href="{$system['system_url']}/blogs/category/{$category['category_id']}/{$category['category_url']}">
                                        {$category['category_name']}
                                    </a>
                                </li>
                            {/foreach}
                            <li>
                                <a class="article-category" href="{$system['system_url']}/blogs/category/0/Uncategorized">
                                    {__("Uncategorized")}
                                </a>
                            </li>
                        </ul>
                        <!-- blogs categoris -->
```
![Categories list 381 single view](https://user-images.githubusercontent.com/1982011/109313265-9836bf00-787a-11eb-8be9-1fb6ce4caa80.png)

to

```
                        <!-- blogs categoris -->
                        <div class="articles-widget-header">
                            <div class="articles-widget-title">{__("Categories")}</div>
                        </div>
                        <div>
                            <select class="form-control" name="category" onchange="location = this.value;">
                                <option>{__("Select Category")}</option>
                                {foreach $blogs_categories as $category}
									<option value="../category/{$category['category_id']}/{$category['category_url']}" {if $article['article']['category_id'] == $category['category_id']}selected{/if}>{__($category['category_name'])}</option>
                                {/foreach}
                            </select>
                        </div>
                        <!-- blogs categoris -->
```
![Categories options 381-374 single view](https://user-images.githubusercontent.com/1982011/109313272-9967ec00-787a-11eb-9a9e-5b5e9eee3cd9.png)

![Categories options single view](https://user-images.githubusercontent.com/1982011/109313282-9bca4600-787a-11eb-8b71-f220e5ae9c9c.png)

you can use the option menu code which is already available start line 491 which helps you also to present the current category name as the one selected in the sidebar.

```
                            <div class="form-group form-row">
                                <label class="col-md-2 form-control-label">
                                    {__("Category")}
                                </label>
                                <div class="col-md-10">
                                    <select class="form-control" name="category">
                                        <option>{__("Select Category")}</option>
                                        {foreach $blogs_categories as $category}
                                        <option value="{$category['category_id']}" {if $article['article']['category_id'] == $category['category_id']}selected{/if}>{__($category['category_name'])}</option>
                                        {/foreach}
                                    </select>
                                </div>
                            </div>
```
![Categories options example](https://user-images.githubusercontent.com/1982011/109313277-9a991900-787a-11eb-8c32-fc190a5d938d.png)

## Issue
https://github.com/T3Social/T3Social-Community/issues/92