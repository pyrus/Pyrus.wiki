## Objective

Help to improve pyrus and be able to run pyrus from a git checkout (`Pyrus/scripts/pyrus`).

## Repositories needed

Clone the following:

* https://github.com/pyrus/Pyrus
* https://github.com/pyrus/Pyrus_Developer/
* https://github.com/pear2/Autoload

Create a local checkout with each of them, e.g.:

    workspaces
      \-Pyrus
      \-Pyrus_Developer
      \-Autoload

## Sample autoloader

After you checked out `Pyrus`:

* `cd Pyrus`
* create `autoload.php` in the _root_
* make sure to adjust the paths to `Pyrus_Developer`

### Content of `autoload.php`

    <?php
    /**
     * @author Brett Bieber
     * @desc   autoload.php
     */

    // load PEAR2\Autoload first
    require_once __DIR__ . '/../Autoload/src/PEAR2/Autoload.php';

    // Setup the local source dir
    PEAR2\Autoload::initialize(__DIR__ . '/src');

    // Setup the Pyrus_Developer checkout
    PEAR2\Autoload::initialize(__DIR__ . '/../Pyrus_Developer/src');

    // Fall back to the local vendor dir
    PEAR2\Autoload::initialize(__DIR__ . '/vendor/php');

## Plugin Development

If you're developing a plugin for pyrus with custom commands, you can add a file
that includes these commands as `data/local-developer-commands.xml`.

You can symlink this file to your local plugin's `commands.xml` file.

For working on Pyrus_Developer for example:

    ln -s ~/workspace/Pyrus_Developer/customcommand/commands.xml ~/workspace/Pyrus/data/local-developer-commands.xml

## Change codez!

Now you can run pyrus from your checkout by executing `php scripts/pyrus`

For convenience, you can symlink `/usr/bin/pyrus`:

    ln -s /Users/bbieber/workspace/Pyrus/scripts/pyrus /usr/bin/pyrus
