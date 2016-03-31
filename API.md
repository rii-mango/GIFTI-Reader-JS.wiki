<a name="gifti"></a>

## gifti : <code>Object</code>
gifti

**Kind**: global variable  

* [gifti](#gifti) : <code>Object</code>
    * [.DataArray](#gifti.DataArray) : <code>function</code>
        * [new gifti.DataArray()](#new_gifti.DataArray_new)
        * [.isPointSet()](#gifti.DataArray+isPointSet) ⇒ <code>boolean</code>
        * [.isTriangles()](#gifti.DataArray+isTriangles) ⇒ <code>boolean</code>
        * [.isNormals()](#gifti.DataArray+isNormals) ⇒ <code>boolean</code>
        * [.isColors()](#gifti.DataArray+isColors) ⇒ <code>boolean</code>
        * [.getDimensions()](#gifti.DataArray+getDimensions) ⇒ <code>number</code>
        * [.getNumElements(dimIndex)](#gifti.DataArray+getNumElements) ⇒ <code>number</code>
        * [.isScalar()](#gifti.DataArray+isScalar) ⇒ <code>boolean</code>
        * [.isTriple()](#gifti.DataArray+isTriple) ⇒ <code>boolean</code>
        * [.isQuad()](#gifti.DataArray+isQuad) ⇒ <code>boolean</code>
        * [.isAscii()](#gifti.DataArray+isAscii) ⇒ <code>boolean</code>
        * [.isBase64Binary()](#gifti.DataArray+isBase64Binary) ⇒ <code>boolean</code>
        * [.isGzipBase64Binary()](#gifti.DataArray+isGzipBase64Binary) ⇒ <code>boolean</code>
        * [.isBase64Encoded()](#gifti.DataArray+isBase64Encoded) ⇒ <code>boolean</code>
        * [.isFloat32()](#gifti.DataArray+isFloat32) ⇒ <code>boolean</code>
        * [.isInt32()](#gifti.DataArray+isInt32) ⇒ <code>boolean</code>
        * [.isUnsignedInt8()](#gifti.DataArray+isUnsignedInt8) ⇒ <code>boolean</code>
        * [.getData()](#gifti.DataArray+getData) ⇒ <code>Float32Array</code> &#124; <code>Uint8Array</code> &#124; <code>Int32Array</code>
    * [.GIFTI](#gifti.GIFTI) : <code>function</code>
        * [new gifti.GIFTI()](#new_gifti.GIFTI_new)
        * [.getPointsDataArray()](#gifti.GIFTI+getPointsDataArray) ⇒ <code>[DataArray](#gifti.DataArray)</code>
        * [.getTrianglesDataArray()](#gifti.GIFTI+getTrianglesDataArray) ⇒ <code>[DataArray](#gifti.DataArray)</code>
        * [.getNormalsDataArray()](#gifti.GIFTI+getNormalsDataArray) ⇒ <code>[DataArray](#gifti.DataArray)</code>
        * [.getColorsDataArray()](#gifti.GIFTI+getColorsDataArray) ⇒ <code>[DataArray](#gifti.DataArray)</code>
        * [.getNumPoints()](#gifti.GIFTI+getNumPoints) ⇒ <code>number</code>
        * [.getNumTriangles()](#gifti.GIFTI+getNumTriangles) ⇒ <code>number</code>
    * [.Label](#gifti.Label) : <code>function</code> &#124; <code>\*</code>
        * [new gifti.Label(attributes)](#new_gifti.Label_new)
    * [.Transform](#gifti.Transform) : <code>function</code>
        * [new gifti.Transform()](#new_gifti.Transform_new)
    * [.isThisFormat(filename)](#gifti.isThisFormat) ⇒ <code>boolean</code>
    * [.parse(xmlStr)](#gifti.parse) ⇒ <code>[GIFTI](#gifti.GIFTI)</code>

<a name="gifti.DataArray"></a>

### gifti.DataArray : <code>function</code>
**Kind**: static class of <code>[gifti](#gifti)</code>  
**Properties**

| Name | Type |
| --- | --- |
| attributes | <code>object</code> | 
| metadata | <code>object</code> | 
| transforms | <code>[Array.&lt;Transform&gt;](#gifti.Transform)</code> | 
| data | <code>Float32Array</code> &#124; <code>Uint8Array</code> &#124; <code>Int32Array</code> | 


* [.DataArray](#gifti.DataArray) : <code>function</code>
    * [new gifti.DataArray()](#new_gifti.DataArray_new)
    * [.isPointSet()](#gifti.DataArray+isPointSet) ⇒ <code>boolean</code>
    * [.isTriangles()](#gifti.DataArray+isTriangles) ⇒ <code>boolean</code>
    * [.isNormals()](#gifti.DataArray+isNormals) ⇒ <code>boolean</code>
    * [.isColors()](#gifti.DataArray+isColors) ⇒ <code>boolean</code>
    * [.getDimensions()](#gifti.DataArray+getDimensions) ⇒ <code>number</code>
    * [.getNumElements(dimIndex)](#gifti.DataArray+getNumElements) ⇒ <code>number</code>
    * [.isScalar()](#gifti.DataArray+isScalar) ⇒ <code>boolean</code>
    * [.isTriple()](#gifti.DataArray+isTriple) ⇒ <code>boolean</code>
    * [.isQuad()](#gifti.DataArray+isQuad) ⇒ <code>boolean</code>
    * [.isAscii()](#gifti.DataArray+isAscii) ⇒ <code>boolean</code>
    * [.isBase64Binary()](#gifti.DataArray+isBase64Binary) ⇒ <code>boolean</code>
    * [.isGzipBase64Binary()](#gifti.DataArray+isGzipBase64Binary) ⇒ <code>boolean</code>
    * [.isBase64Encoded()](#gifti.DataArray+isBase64Encoded) ⇒ <code>boolean</code>
    * [.isFloat32()](#gifti.DataArray+isFloat32) ⇒ <code>boolean</code>
    * [.isInt32()](#gifti.DataArray+isInt32) ⇒ <code>boolean</code>
    * [.isUnsignedInt8()](#gifti.DataArray+isUnsignedInt8) ⇒ <code>boolean</code>
    * [.getData()](#gifti.DataArray+getData) ⇒ <code>Float32Array</code> &#124; <code>Uint8Array</code> &#124; <code>Int32Array</code>

<a name="new_gifti.DataArray_new"></a>

#### new gifti.DataArray()
The DataArray constructor.

<a name="gifti.DataArray+isPointSet"></a>

#### dataArray.isPointSet() ⇒ <code>boolean</code>
Returns true if this data array represents a point set.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isTriangles"></a>

#### dataArray.isTriangles() ⇒ <code>boolean</code>
Returns true if this data array represents triangle indices.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isNormals"></a>

#### dataArray.isNormals() ⇒ <code>boolean</code>
Returns true if this data array represents normals.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isColors"></a>

#### dataArray.isColors() ⇒ <code>boolean</code>
Returns true if this data array represents normals.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+getDimensions"></a>

#### dataArray.getDimensions() ⇒ <code>number</code>
Returns the number of dimensions of this data array.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+getNumElements"></a>

#### dataArray.getNumElements(dimIndex) ⇒ <code>number</code>
Returns the number of elements in the specified dimension.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  

| Param | Type |
| --- | --- |
| dimIndex | <code>number</code> | 

<a name="gifti.DataArray+isScalar"></a>

#### dataArray.isScalar() ⇒ <code>boolean</code>
Returns true if this data array represents scalar data.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isTriple"></a>

#### dataArray.isTriple() ⇒ <code>boolean</code>
Returns true if this data array is in triples.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isQuad"></a>

#### dataArray.isQuad() ⇒ <code>boolean</code>
Returns true if this data array is in quads.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isAscii"></a>

#### dataArray.isAscii() ⇒ <code>boolean</code>
Returns true if this data array is encoded in ASCII format.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isBase64Binary"></a>

#### dataArray.isBase64Binary() ⇒ <code>boolean</code>
Returns true if this data array is encoded in Base64 format.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isGzipBase64Binary"></a>

#### dataArray.isGzipBase64Binary() ⇒ <code>boolean</code>
Returns true if this data array is encoded in GZIP-Base64 format.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isBase64Encoded"></a>

#### dataArray.isBase64Encoded() ⇒ <code>boolean</code>
Returns true if this data array uses Base64 encoding.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isFloat32"></a>

#### dataArray.isFloat32() ⇒ <code>boolean</code>
Returns true if the datatype is 32-bit floating point.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isInt32"></a>

#### dataArray.isInt32() ⇒ <code>boolean</code>
Returns true if the datatype is 32-bit signed integer.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+isUnsignedInt8"></a>

#### dataArray.isUnsignedInt8() ⇒ <code>boolean</code>
Returns true if the datatype is 8-bit unsigned integer.

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.DataArray+getData"></a>

#### dataArray.getData() ⇒ <code>Float32Array</code> &#124; <code>Uint8Array</code> &#124; <code>Int32Array</code>
Returns the data as a typed array (either Float32Array, Uint8Array or Int32Array)

**Kind**: instance method of <code>[DataArray](#gifti.DataArray)</code>  
<a name="gifti.GIFTI"></a>

### gifti.GIFTI : <code>function</code>
**Kind**: static class of <code>[gifti](#gifti)</code>  
**Properties**

| Name | Type |
| --- | --- |
| attributes | <code>object</code> | 
| metadata | <code>object</code> | 
| labelTable | <code>[Array.&lt;Label&gt;](#gifti.Label)</code> | 
| dataArrays | <code>[Array.&lt;DataArray&gt;](#gifti.DataArray)</code> | 


* [.GIFTI](#gifti.GIFTI) : <code>function</code>
    * [new gifti.GIFTI()](#new_gifti.GIFTI_new)
    * [.getPointsDataArray()](#gifti.GIFTI+getPointsDataArray) ⇒ <code>[DataArray](#gifti.DataArray)</code>
    * [.getTrianglesDataArray()](#gifti.GIFTI+getTrianglesDataArray) ⇒ <code>[DataArray](#gifti.DataArray)</code>
    * [.getNormalsDataArray()](#gifti.GIFTI+getNormalsDataArray) ⇒ <code>[DataArray](#gifti.DataArray)</code>
    * [.getColorsDataArray()](#gifti.GIFTI+getColorsDataArray) ⇒ <code>[DataArray](#gifti.DataArray)</code>
    * [.getNumPoints()](#gifti.GIFTI+getNumPoints) ⇒ <code>number</code>
    * [.getNumTriangles()](#gifti.GIFTI+getNumTriangles) ⇒ <code>number</code>

<a name="new_gifti.GIFTI_new"></a>

#### new gifti.GIFTI()
The GIFTI constructor.

<a name="gifti.GIFTI+getPointsDataArray"></a>

#### giftI.getPointsDataArray() ⇒ <code>[DataArray](#gifti.DataArray)</code>
Returns the point set data array.

**Kind**: instance method of <code>[GIFTI](#gifti.GIFTI)</code>  
<a name="gifti.GIFTI+getTrianglesDataArray"></a>

#### giftI.getTrianglesDataArray() ⇒ <code>[DataArray](#gifti.DataArray)</code>
Returns the triangle indices data array.

**Kind**: instance method of <code>[GIFTI](#gifti.GIFTI)</code>  
<a name="gifti.GIFTI+getNormalsDataArray"></a>

#### giftI.getNormalsDataArray() ⇒ <code>[DataArray](#gifti.DataArray)</code>
Returns the normals data array.

**Kind**: instance method of <code>[GIFTI](#gifti.GIFTI)</code>  
<a name="gifti.GIFTI+getColorsDataArray"></a>

#### giftI.getColorsDataArray() ⇒ <code>[DataArray](#gifti.DataArray)</code>
Returns the colors data array.

**Kind**: instance method of <code>[GIFTI](#gifti.GIFTI)</code>  
<a name="gifti.GIFTI+getNumPoints"></a>

#### giftI.getNumPoints() ⇒ <code>number</code>
Returns the number of points.

**Kind**: instance method of <code>[GIFTI](#gifti.GIFTI)</code>  
<a name="gifti.GIFTI+getNumTriangles"></a>

#### giftI.getNumTriangles() ⇒ <code>number</code>
Returns the number of triangles.

**Kind**: instance method of <code>[GIFTI](#gifti.GIFTI)</code>  
<a name="gifti.Label"></a>

### gifti.Label : <code>function</code> &#124; <code>\*</code>
**Kind**: static class of <code>[gifti](#gifti)</code>  
**Properties**

| Name | Type |
| --- | --- |
| key | <code>string</code> | 
| r | <code>number</code> | 
| g | <code>number</code> | 
| b | <code>number</code> | 
| a | <code>number</code> | 
| label | <code>string</code> | 

<a name="new_gifti.Label_new"></a>

#### new gifti.Label(attributes)
The Label constructor.


| Param | Type |
| --- | --- |
| attributes | <code>object</code> | 

<a name="gifti.Transform"></a>

### gifti.Transform : <code>function</code>
**Kind**: static class of <code>[gifti](#gifti)</code>  
**Properties**

| Name | Type |
| --- | --- |
| dataSpace | <code>string</code> | 
| transformedSpace | <code>string</code> | 
| matrixData | <code>Array.&lt;number&gt;</code> | 

<a name="new_gifti.Transform_new"></a>

#### new gifti.Transform()
The Transform constructor.

<a name="gifti.isThisFormat"></a>

### gifti.isThisFormat(filename) ⇒ <code>boolean</code>
Returns true if this filename contains ".gii"

**Kind**: static method of <code>[gifti](#gifti)</code>  

| Param |
| --- |
| filename | 

<a name="gifti.parse"></a>

### gifti.parse(xmlStr) ⇒ <code>[GIFTI](#gifti.GIFTI)</code>
Parses GIFTI data.

**Kind**: static method of <code>[gifti](#gifti)</code>  

| Param | Type |
| --- | --- |
| xmlStr | <code>string</code> | 

