# Welcome to the astridAdBundle

This bundle allows you to post modify and delete adverts. It is made of a web interface as well as an API.

The purpose of this document is to give indications as to how to install the bundle, and how to use the API. If you find that any of the instruction as unclear or erroneous, feel free to email me at astriddegaste@gmail.com.

## Bundle Installation

First, either download or clone the bundle in your server's root folder. Then, using your terminal, move to the bundle's folder and enter the command `composer update`. 

### database setup

First, create a database giving it the name you want. Then change the database name in the file `app/config/parameters.yml`.
Go back on the terminal and enter the following command : 
```
php bin/console doctrine:schema:update --force 
```

Once this is done, upload the files `city_france.sql` and `category.sql` (found in the root file) to your database.

## Using the API

The API allows you to retrieve lists of ads of given categories and cities, retrieve ads, add, edit or delete them.

### Retrieving lists or specific ads

The method for retrieving ads is GET, and the URL is `your-website-name/web/app_dev.php/api/get`.
If you want to get a list of ads from a certain city, just add the `city` parameter with either the id number or the name of that city. E.g:
```
GET your-website-name/web/app_dev.php/api/get?city=paris
```

If you want to get ads from a certain category, add the `category parameter` with the category slug or id number. E.g:
```
GET your-website-name/web/app_dev.php/api/get?category=furniture
```

Now if you want to filter your results by both category and city, simply combine the two:
```
GET your-website-name/web/app_dev.php/api/get?category=furniture&city=paris
```

If more than ten ads correspond to your search, only the first ten will appear, in order to get next batch of ten, add the parameter `page=2`, `page=3`...

Finally, if you want to get a specific ad, just use `advert` as a parameter with the advert slug or id number.


### Adding an ad or a picture

Ads and pictures are added separately. In order to add a new advert, use the method POST and the URL `your-website-name/web/app_dev.php/api/add`. Then enter a json array with :
- the advert title,
- the advert description,
- the city,
- the category,
- the price (optional).

Example:

```
POST your-website-name/web/app_dev.php/api/add

{
  "title":"test",
  "description":"this is a test",
  "price":"13",
  "category":"FURNITURE",
  "city":"PARIS"
}
```

If you want to add a picture, use the following method and URL, then upload a file that's under 8MB and is JPG, JPEG, or PNG. Make sure to specify which advert you are adding the picture to, using advert slug or ID number.
```
POST your-website-name/web/app_dev.php/api/addphoto?advert=42
```

### Editing an advert

Editing an advert is almost the same as adding one, only you need to provide information as to which advert you need to edit in the URL. E.g.
```
POST your-website-name/web/app_dev.php/api/edit/51

{
  "title":"test",
  "description":"this is a test",
  "price":"13",
  "category":"FURNITURE",
  "city":"PARIS"
}
```

### Deleting an advert

Deleting an advert is done with the DELETE method and the following URL `your-website-name/web/app_dev.php/api/delete`. The parameter, advert, accepts either the advert's ID number or its slug. The associated photos will also be deleted. E.g.
```
DELETE your-website-name/web/app_dev.php/api/delete?advert=51
```

### Adding a city or category. 

Adding a city or a category is quite similar to adding an advert, only the only parameter needed is the city or category name.
```
POST your-website-name/web/app_dev.php/api/add{city/category}

{
  "name":"{Madrid/Antiques}",

}
```

---
That's it, you are ready to use the astridAdBundle, enjoy!
