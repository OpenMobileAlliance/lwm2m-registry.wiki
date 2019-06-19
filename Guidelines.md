This page explains how to construct and register a LwM2M Object/Resource.

# LwM2M Objects

## `Name`
 * Name of the Object.
 * For details see "Name" below.
 * The "Name" value is duplicated in the title of the tool and in the definition of the Object.

## `Description`
 * Make it precise and short.
 * This value is used to populate the description field in the [OMNA LwM2M Registry](http://www.openmobilealliance.org/wp/OMNA/LwM2M/LwM2MRegistry.html). 
 * The length of the description is limited to 134 characters.

## `Object Definition`

### Operations
* These are operations related to the LwM2M Editor Tool:
  * `Edit`
  * `Save`
  * `Move` (only available under Resources Definitions)

### `Name`
 * Name of the Object.
 * This is the value that will appear inside of the Object file.
 * If it has more than one word then, the beginning of each word should be capitalized. 
 * Be aware that IPSO Working Group, pay special attention to the meaning of the name. Sometimes the names should be specific other times should be more general. The best is to check with the group in case of doubt.

### `ObjectID`
 * `Range 0 - 1023`
  * Reserved for Objects defined by OMA Working Groups.

 #### Available to the public:
 * `Range 2048 - 10240`
  * Dedicated to 3rd party Standards Organizations or Alliances.

 * `Range 10241 - 26240`
  * Dedicated to private companies or individuals.

 >Note:
 >Object ID is formally allocated by OMA staff. 
 >
 >If you would like to reserved an ID please get in contact via
 >GitHub Issues or via email: helpdesk@omaorg.org.

### `ObjectVersion`
 * This is related to the version of the Object.
 >Please ensure that the version is aligned with the definition of the URN. (see below).

### `LWM2MVersion`
 * The value of this element indicates the version of the LwM2M protocol.
 >Please ensure that this value matches the schema defined in ```xsi:noNamespaceSchemaLocation```.
 >
 >OMA may update the schema, e.g.: ```LWM2M.xsd```, ```LWM2M-v1_1.xsd```, or new ones in the future.

### `Object URN`
 * The composition of this element is: ```urn:oma:lwm2m:oma|ext|x<ObjectID>:<version>```
  * The category: 
   * `oma`, 
   * `ext`, 
   * `x` 
indicates different ranges and different stakeholders as described in `Object ID`

 * `version` indicates the Object Version:
  * `1.0` can be omitted, e.g. `urn:oma:lwm2m:x:10241`
  * `1.1` must be included, e.g.: `urn:oma:lwm2m:x:10241:1.1`
 
### `Instances`
 * Two possible values:
  * `multiple`
   * It means that it is possible to have more than one instantiation of the Object.

  * `single`
   * There is only one instantiation of the Object.

### `Mandatory`
 * `Optional` 
  * It is the default value. `Mandatory` is restricted to some Objects defined by OMA DMSE Working Group.

# Resource Definition

## Editing Operations

## Resource ID

## Resource Name

## Resource Operations

## Resource Instances

## Resource Mandatory

## Resource Type

## Resource Range or Enumeration

## Resource Units

## Resource Description









