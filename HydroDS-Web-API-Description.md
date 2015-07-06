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

##Web API end point for listing supported services:
- HTTP method: GET
- URL: http://hydro-ds.uwrl.usu.edu:20199/api/dataservice/capabilities/list
- response JSON data: {'success': true, 'data':[{'service_name': name of the service, 'description': description of the service, 'service_info_url': url for detail service information}, {...}], 'error':[]}

##Web API end point for getting information on a specific service:
- HTTP method: GET
- URL: http://hydro-ds.uwrl.usu.edu:20199/api/dataservice/info/[service_name]
- response JSON data: {'success': true, 'data':{'[service_name]': {'parameters':[{'name': name of parameter, 'description': description of parameter, 'required': true/false, 'type': parameter data type}, {...}], 'error':[]}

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
 - response JSON data: {'success': true, 'data':{'output_raster': url of the output raster file}, 'error':[]}
- Description: **Subset raster to reference**
  - HTTP method: GET
  - URL: http://hydro-ds.uwrl.usu.edu:20199/api/dataservice/subsetrastertoreference
  - Query parameters:
    - parameter name: **input_raster**
    - value type: string (HydroDS url file path of a raster file (user owned) to be subsetted)
    - required: yes
    - parameter name: **reference_raster**
    - value type: string (HydroDS url file path of a raster file (user owned) to be used as a reference for subsetting)
    - required: yes
    - parameter name: **output_raster**
    - value type: string (name for the output raster file)
    - required: yes   
 - response JSON data: {'success': true, 'data':{'output_raster': url of the output raster file}, 'error':[]}
- Description: **Subset NetCDF to reference raster**
  - HTTP method: GET
  - URL: http://hydro-ds.uwrl.usu.edu:20199/api/dataservice/subsetnetcdftoreference
  - Query parameters:
    - parameter name: **input_netcdf**
    - value type: string (HydroDS url file path for a NetCDF file (user owned) to be subsetted or a file name of NetCDF data resource file supported by HydroDS)
    - required: yes
    - parameter name: **reference_raster**
    - value type: string (HydroDS url file path of a raster file (user owned) to be used as a reference for subsetting)
    - required: yes
    - parameter name: **output_netcdf**
    - value type: string (name for the output netcdf file)
    - required: yes   
 - response JSON data: {'success': true, 'data':{'output_netcdf': url of the output NetCDF file}, 'error':[]}
- Description: **Subset NetCDF by time dimension**
  - HTTP method: GET
  - URL: http://hydro-ds.uwrl.usu.edu:20199/api/dataservice/subsetnetcdfbytime
  - Query parameters:
    - parameter name: **input_netcdf**
    - value type: string (HydroDS url file path for a NetCDF file (user owned) to be subsetted)
    - required: yes
    - parameter name: **time_dim_name**
    - value type: string (name of the time dimension variable in the input NetCDF file)
    - required: yes
    - parameter name: **start_time_index**
    - value type: integer (day of the start year)
    - required: yes
    - parameter name: **end_time_index**
    - value type: integer (day of the end year)
    - required: yes
    - parameter name: **output_netcdf**
    - value type: string (name for the output NetCDF file)
    - required: yes   
 - response JSON data: {'success': true, 'data':{'output_netcdf': url of the output NetCDF file}, 'error':[]}