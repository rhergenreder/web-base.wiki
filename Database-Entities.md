### Defining Database Entities

A Database Entity is represented as a class inheriting from `\Core\Objects\DatabaseEntity\Controller\DatabaseEntity`. Each property, as long as not attributed by `Transient`, will be mapped to a column in the related table. The table name will be the same as the class name, while the property names will be transformed to snake_case.

#### Property Types

The following table demonstrates, what column type is used in the database for a given PHP type. By default, all columns will have the `NOT NULL` attribute, except the PHP type is nullable (prefixed with `?`)

|PHP type|Column type|Comment|
|--------|-----------|-------|
|`int`|`INTEGER`||
|`float`|`FLOAT`||
|`double`|`DOUBLE`||
|`\DateTime`|`DATETIME`||
|`string`|`TEXT`||
|`string`|`VARCHAR(n)`|when attributed with `MaxLength`|
|`string`|`BIGINT`|when attributed with `BigInt`|
|`bool`|`BOOLEAN`|mostly `tinyint(1)`|
|`array`|`JSON`|when attributed with `Json`|
|`array`|(new table)|when attributed with `Multiple` or `MultipleReference`|
|(class)|`int`|with an Foreign Key Constraint|

Any other type or insufficient attribute will raise an Exception.

#### Attributes
The namespace `\Core\Objects\DatabaseEntity\Controller\Attribute` comes with the following attributes:

- `BigInt(bool $unsigned = false`): Will create a BIGINT column
- `DefaultValue(mixed $value)`: Results in a `DEFAULT $value` statement
- `Enum(string ...$values)`: For MySQL it will create an `ENUM` column, for PostgreSQL a `TYPE` is created.
- `EnumArr(array $values)`: Same as `Enum` but with a different constructor
- `ExtendingEnum(array $mappings)`: Will create an enum column which hold information about inheriting classes. See [Extending Classes](#extending-classes) for more information.
- `Json`: Will create a `JSON` column for array or mixed types
- `MaxLength(int $maxLength)`: Will create a `VARCHAR($maxLength)` column for string types
- `Multiple(string $className`): Will create a n:m table. For more information, see: [Many to Many](#many-to-Many)
- `MultipleReference(string $className`, string $thisProperty, string $relProperty = "id"): Will create a n:m table which can hold additional properties. For more information, see: [Many to Many](#many-to-Many)
- `NoFetch`: When a property is attributed with NoFetch, the database entity handler will not follow a foreign key when fetching recursively. This is useful for preventing circular links
- `Transient`: Properties marked as transient will not be persisted in the database
- `Unique(string ...$columns)`: Marks the column as unique. If no column name is given, it matches the attributed property name
- `UsePropertiesOf(string $class)`: If the class has this attribute, the database entity handler will persist all properties of the given class rather than the current class. WARNING: this is an experimental feature and not properly tested.
- `Visibility(int $visibility, int ...$groups)`: Specifies, for what group the property is returned by the REST-API. By default, a property is always returned.

#### Many to Many
If you want to represent an n:m relation, for example a user having multiple groups as well as a group can belong to multiple users, the `Multiple` attribute can be used. For example, the User class defines the following property:

```php
class User extends DatabaseEntity {
  // (...)

  #[Multiple(Group::class)]
  public array $groups;
}
```

This will result in a table called `NM_User_groups` being created. However, sometimes you want to have additional information stored inside the relation, for example an entry date. This could be implemented by creating a new class like:

```php
class Membership extends DatabaseEntity {
   public User $user;
   public Group $group;
   public \DateTime $entryDate;
}
```

The property holding the n:m relation will then look like this:


```php
class User extends DatabaseEntity {
  // (...)

  #[MultipleReference(Membership::class, "user", "id")]
  public array $groups;
}
```

Note that the constructor of `MultipleReference` now receives 3 parameters:
1. The class holding both references to user and group as well as our additional data
2. The name of the property inside the Membership class referencing to the User class
3. The name of the primary column inside the Group class (which is "id" most of the time)

#### Extending Classes
Sometimes you want to persist multiple classes inside one table. This can be achieved by creating one super class and let other class inherit from this class. Additionally, you want the super class to have one property which holds the information what inheriting class should be instantiated when fetched. This is done using the `ExtendingEnum` attribute as follows:

```php
class Super extends DatabaseEntity {
   #[ExtendingEnum([
      "a" => InheritingA::class,
      "b" => InheritingB::class,
   ])]
   public array $type;
}

class InheritingA extends Super { }
class InheritingB extends Super { }
```

The database entity handler will now create an enum-column called "type" which can hold either "a" or "b" as value.

#### Extending Core Entities
If you want to add additional data to already existing core entities such as `User`, you can simply create an own User class inside `\Site\Objects\DatabaseEntity` and inherit from the Core User class.

```php

namespace Site\Objects\DatabaseEntity;

class User extends \Core\Objects\DatabaseEntity\User {

    private int $someNewColumn;

}