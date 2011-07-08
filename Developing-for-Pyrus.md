## Objective

Help to improve pyrus and be able to run pyrus from a git checkout (`PEAR2_Pyrus/scripts/pyrus`).

## Repositories needed

Clone the following:

* https://github.com/pear2/PEAR2_Pyrus
* https://github.com/pear2/PEAR2_Pyrus_Developer/

Create a local checkout with each of them, e.g.:

    workspaces
      \-PEAR_Pyrus
      \-PEAR_Pyrus_Developer

## Sample autoloader

After you checked out `PEAR2_Pyrus`:

* `cd PEAR2_Pyrus`
* create `autoload.php` in the _root_
* make sure to adjust the paths to `PEAR2_Pyrus_Developer`

### Content of `autoload.php`

    <?php
    /**
     * @author Brett Bieber
     * @desc   autoload.php
     */

    // load PEAR2\Autoload first
    require_once __DIR__ . '/../PEAR2_Autoload/src/PEAR2/Autoload.php';

    // Setup the local source dir
    PEAR2\Autoload::initialize(__DIR__ . '/src');

    // Setup the Pyrus_Developer checkout
    PEAR2\Autoload::initialize(__DIR__ . '/../PEAR2_Pyrus_Developer/src');

    // Fall back to the local vendor dir
    PEAR2\Autoload::initialize(__DIR__ . '/vendor/php');

## Change codez!

This is all, now you can run pyrus from your checkout.
