# Edit Map

## `clearAreaMap() -> {void}`

Clear area map

### Parameters

none

### Return Value

none

### Example

```typescript
...
axMap.clearAreaMap();
...
````

## `clearFeature() -> {void}`

Clear map data

### Parameters

none

### Return Value

none

### Example

```typescript
...
axMap.clearFeature();
...
````

## `deleteFeature(id) -> {void}`

deletes the specified feature

### Parameters

| Name | Data Type | Description |
| ---- | -------- | ------------ |
| `id` | string | feature identifier |

### Return Value

none

### Example

```typescript
...
axMap.deleteFeature("<featureId>");
...
````

## `editPose(coordinates, properties opt) -> {void}`

Set the current point pose

### Parameters

| Name | Data Type | Description |
| -------------- | ------------- | ---------------- |
| `coordinates` | array<number> | coordinates [x, y] |
| `properties` | object | optional; custom properties |

### Return Value

none

### Example

```typescript
...
axMap.editPose([0, 0]);
...
````

## `endEditPose() -> {object}`

Cancel the current point pose

### Parameters

none

### Return Value `object`

Edited pose

### Example

```typescript
...
const post = axMap.endEditPose();
...
````
