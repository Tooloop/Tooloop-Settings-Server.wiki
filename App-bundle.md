# Tooloop app bundle

## Bundle structure

ZIP file containing:

<APP_NAME> - <VERSION>.zip

```
./
|- bundle.definition
|- preview-image.jpg (320 × 180 px)
|- README.md
|- LICENSE.md
|
+- scripts/
|   |- install.sh
|   |- uninstall.sh
|   |- start-presentation.sh
|   |- stop-presentation.sh
|
+- presentation/
|   |- ...
|
+- data/ (optional)
|   |- ...
|
+- settings/ (optional)
    |- controller.py
    |- settings.html
    |- widget.html
```

## Bundle infos

bundle.definition

```
bundle_definition = {
  'name': 'Awesome Super Trooper',
  'description': '256 characters short description',
  'media': [
    {
      'type': 'video',
      'url': 'https://youtu.be/GynFoGzOWds',
      'description': 'Awesome Super Trooper 1.0 will so make you happy'
    }, {
      'type': 'image',
      'url': 'https://www.cool-dude.com/awesome-super-trooper/img/app-preview-1.jpg',
      'description': 'The new admin panel gives you complete control'
    }, {
      'type': 'image',
      'url': 'https://www.cool-dude.com/awesome-super-trooper/img/app-preview-2.jpg',
      'description': 'Up to 100 layers'
    }, {
      'type': 'video',
      'url': 'https://vimeo.com/6912147',
      'description': 'Getting started'
    }
  ],
  'version': '1.0',
  'last_updated': '2017-01-22',
  'license': 'Commercial',
  'price_euro': 29,
  'category': 'Tools',
  'tags': ['media', 'and', 'shit'],
  'developer': 'Cool dude',
  'support_url': 'http://www.cool-dude.com/awesome-super-trooper/',
  'compatibility': {
    'S': False,
    'M': True,
    'L': True
  }
}
```
