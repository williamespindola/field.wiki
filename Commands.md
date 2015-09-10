To run field just execute `php vendor/bin/field` by combining with commands bellow
## Initialise 

Start creating the config file to keep your database credentials, the Field will use this for the CRUD. Optionaly you can pass a custom path to create the `field.config.php` file and in the future just use `-c you/path/field.config.php` to run.

```bash
Usage:
  init [<path>]

Arguments:
  path                  Which path should we initialize for Field?
```

##Schema
We make a userfull database schema for this project, and your can see this on [data/](data/) folder. And we have some command to help you to create the tables in your db.

```bash
Usage:
  schema [options] [--] [<show-only>]

Arguments:
  show-only                          Show sql instead install
```

## Create
With the create command you can create Fields and Collections.

```bash
Usage:
  create [options] [--] <Field|Collection> <name> <label> [<type>] [<collection>]

Arguments:
  Field|Collection                   Field or Collection
  name                               The name is the identify of our Field or your Collection
  label                              The Label for the presentation of your Field or Collection
  type                               The type of field (only field has types)
  collection                         The collection name of field new field
```

Some examples!  

creating a Collection

```bash
php vendor/bin/field create Collection header Header
```
creating a Field

```bash
php vendor/bin/field create Field keywords Keywords text header 
```