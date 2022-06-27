# The Integrated Platform - Datalayer

The purpose behind implementing a datalayer for the Integrated Platform is to provide a simple, fairly standard method for sharing data between the host (dealer) website, and the application itself.  This will enable Ava to use more contextually relevant information in  the various API calls between the client and the server.

## Critical Considerations

Before getting into the setup, there are just a couple of things to keep in mind when using the datalayer:

* In the examples outlined below, you will see that the full path to the datalayer is referenced each time it is used.  This is because the reference to the array may change after the api initializes. i.e. if you save a reference to the [push()](#push-method) method before the api loads, then you will be pushing to the wrong object after the load finishes, and the app won't see your data.

## Setup

The datalayer is an "always-on" feature, so it will be available to you as soon as the api has hydrated.  In order to use it, you will need to either:

a. pre-initialize the api object, or;

b. wait for the api to finish loading

The most effective/reliable method would be pre-initializing the api object, as outlined [below](#pre-initialize-the-api-object).  Additional methods will also be included in the [advanced usage](#advanced-usage) section.

### Pre-initialize the API Object

<details>
<summary>Complete Example</summary>

```ts
<script type="application/javascript">
  window.askAva = (window.askAva || {
    datalayer: []
  });

  window.askAva.datalayer.push("asset", {
    status: 'New',
    year: '2022',
    make: 'Mazda',
    model: 'CX-30',
    trim: 'GT w/Turbo',
    exteriorColor : 'Red',
    vin : '3MVDMBDYXNM433197', 
    msrp : '40450', 
    displayedPrice : '40450',
    engine : '2.5L 4cyl',
    transmission : 'Automatic',
    interiorColor : 'Black',
    stockNumber : 'N433197'
  });

  // Optional - define a function wrapper, to make accessing the datalayer easier
  const askAvaData = {
    push: (...args) => window.askAva.datalayer.push(...args),
    get: (...args) => window.askAva.datalayer.get(...args),
  }
</script>

<script src="https://assets.askava.ai/v1/bootstrap.js?widgetId=EJNZ0jqzoO6J" async defer></script>
```

</details>

* Before you can use the datalayer, there needs to be an array to push into.  When pre-initializing the api object, you are creating your own array, and the core api layer will reuse that object.
  
  ```ts
  <script type="application/javascript">
    window.askAva = (window.askAva || {
      datalayer: []
    });
  </script>
  ```

### Push data into the datalayer

* After the api object is initialized, either by the api core or by your own action, you can push data into the datalayer, which will, in effect, expose it for use in the widget.  See [Known Structures](#known-structures) below to see what fields are available, as well as their types.

  ```ts
  <script>
    window.askAva.datalayer.push("asset", {
      status: 'Used',
      year: '2020',
      make: 'Ford',
      model: 'Fusion',
      trim: 'SE',
      exteriorColor : 'Red',
      vin : '3FA6P0HD1LR182816', 
      msrp : '31999', 
      displayedPrice : '31999',
      engine : '1.5L 4cyl',
      transmission : 'Automatic',
      interiorColor : 'Othr',
      stockNumber : 'N104982A'
    })
  </script>
  ```

## Datalayer Access Interfaces

The datalayer has methods which provide access to some basic CRUD functionality:

1. `push(type: StructType | string, data: Struct, query?: QueryDef)` <a href="#push-method" id="push-method">#</a>
  
    The `push()` method appends an object to the datalayer (or otherwise mutates, depending on the circumstance), as well as capturing metadata about the data that allows it to be queried later on

    * The `type` parameter indicates to the application what the data pertains to. There are various "well-known" types that the app is aware of, which is how it can know what data to use in which circumstance.  See [Known Structures](#known-structures) below for a breakdown of the current `type` structures
      * Any arbitrary `type` parameter may be specified, but using any other than the "well-known" types will not be very effective, because the app will not know what to do with them.
    * The `data` parameter is an object matching the structure of the defined `type`.   These object structures are defined below in `Known Structures`.
      * If the `type` parameter is not a "well-known" type, then the data structure may be any arbitrary object structure.

    * **_WIP_**: The `query` parameter allows you to define some metadata that will be used to match against preexisting records.  If the criteria matches an existing record, that record will be replaced with the new one.
      * **_NOT YET IMPLEMENTED_**

2. **_WIP_**: `get(type: StructType, query?: QueryDef)`  <a href="#get-method" id="get-method">#</a>

    **_NOT YET IMPLEMENTED_**
    The `get()` method should be used as the way to retrieve pre-existing records from the datalayer.

    * The `type` parameter is the same as defined above for the [push method](#push-method)
    * The `query` parameter defines additional constraints to match against when retrieving a record.

## Known structures

1. Asset Information
  * `StructType` type parameter: `asset`

```ts
type AssetInfo = {
    status: string;             // Used
    year: string;               // 2020
    make: string;               // Ford
    model: string;              // Fusion
    trim: string;               // SE
    exteriorColor: string;      // Red
    vin: string;                // 3FA6P0HD1LR182816
    msrp: string;               // 31999
    displayedPrice: string;     // 31999
    engine: string;             // 1.5L 4cyl
    transmission: string;       // Automatic
    interiorColor: string;      // Othr
    stockNumber: string;        // N104982A
}
```

## Querying data

_**NOT YET IMPLEMENTED**_

## Advanced Usage

* Waiting for api hydration **_TBD_**