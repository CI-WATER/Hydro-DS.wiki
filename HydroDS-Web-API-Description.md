##HydroDS Web API (DRAFT)##

**Web API Response Format:**
- HTTP Code: 200
  - A JSON dictionary with 3 keys
    - 'success': true or false
    - 'data': a list of values (empty if success key has value of false)
    - 'error': a list of messages (empty if success key has value of true)
- HTTP Code: 400
  - A JSON dictionary with keys representing each of the problematic query parameters and a corresponding error message
- HTTP Code: 401
  - A JSON dictionary: {'details':'Invalid username/password.'}
- HTTP Code: 404
  - A JSON dictionary: {'detail': 'message indicating what was not found'}
- HTTP Code:405
  - A JSON dictionary: {"detail": 'a message indicating what HTTP method is not allowed.'}

##Here is a list of currently supported Web API end points:

- Description: **Subset raster**
  - HTTP method: GET
  - URL: http://hydro-ds.uwrl.usu.edu:20199/api/dataservice/rastersubset
  - Query parameters:
    - parameter name: **xmin**
    - value type: decimal
    - required: yes
    - parameter name: **xmax**
    - value type: decimal
    - required: yes
    - parameter name: **ymin**
    - value type: decimal
    - required: yes
    - parameter name: **ymax**
    - value type: decimal
    - required: yes
 - response JSON data: {'success': true, 'data':{'output_raster': url of the output raster}, 'error':[]}
- Description: **Subset raster to reference**
  - HTTP method: GET
  - URL: http://hydro-ds.uwrl.usu.edu:20199/api/dataservice/subsetrastertoreference
  - Query parameters:
    - parameter name: **input_raster**
    - value type: string (HydroDS url file path of a raster file (user owned) to be subsetted)
    - required: yes
    - parameter name: **reference_raster**
    - value type: string (HydroDS url file path of a raster file (user owned) to be used as a reference)
    - required: yes
    - parameter name: **output_raster**
    - value type: string (name for the output raster file)
    - required: yes   
 - response JSON data: {'success': true, 'data':{'output_raster': url of the output raster}, 'error':[]}