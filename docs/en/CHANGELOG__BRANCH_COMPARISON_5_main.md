# Breaking changes: 5 -> main

Compared: `5` (fa159d4) -> `main` (cae0761), generated 2026-12-07.

## Summary

The module now targets Silverstripe CMS/framework 6 only, and `ShareThisSimpleProvider` changes parent class, a property name and a method signature.

## Breaking changes

### PHP

- `Sunnysideup\ShareThisSimple\Api\ShareThisSimpleProvider::setImageMethods()` now requires an `array` (was `string`). Callers passing a string will get a TypeError. Pass an array of method names.
- `ShareThisSimpleProvider` protected property `$hashTagArray` was renamed to `$hashTagsArray`. Subclasses or code reading or writing the old name will break. Update to the new name.
- `ShareThisSimpleProvider` now extends `SilverStripe\Model\ModelData` instead of `ViewableData` (this follows the framework 6 change). Custom subclasses must be compatible with the new parent.
- Behaviour change: image lookup now checks `<Method>ID` on the shared object (`$this->object->{$imageField}`) rather than on the provider. Share images that were previously not found may now appear.
- Behaviour change: config is now read from the class name `self::class`, not the string `'ShareThisSimpleProvider'`. Config set under the old short name (`image_methods`, `description_method`) may no longer apply. Move it to `Sunnysideup\ShareThisSimple\Api\ShareThisSimpleProvider` (unconfirmed, depends on class name remapping).

### Configuration

- `_config/database.legacy.yml`: the `SilverStripe\ORM\DatabaseAdmin.classname_value_remapping` entries are removed (commented out). Old database rows that hold the legacy class names `ShareThisSimpleProvider` or `ShareThisSimpleExtension` are no longer remapped. Migrate those values manually if present.

### Composer

- `silverstripe/cms` constraint changed from `^4.0 || ^5.0` to `^6.0`. Sites on CMS 4 or 5 can no longer install this branch.
- Added `silverstripe/framework` `^6.3.10` as a requirement.
