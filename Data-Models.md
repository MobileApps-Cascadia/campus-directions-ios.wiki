Table Name: **QR_CODES**  
Model: **QRCode**  
**Parameter**	**Data Type**	**Constraints/Notes**   
id (PrimaryKey)	String	        Required. Reference to location of QR sign on campus.  
name (SortKey)	String	        Name of location.  
lat	        Float	        Latitude measured in degrees. Latitude of QR sign.  
lng	        Float	        Longitude measured in degrees. Longitude of QR sign.  

Table Name: **BUILDINGS**
Model: **Building**
**Parameter**	**Data Type**	**Constraints/Notes**
id (PrimaryKey)	String	        Building Code (eg: Library 2= LB2)
name (SortKey)	String	        Required. Building name (eg: Library 2)
lat	        Float	        Latitude measured in degrees.
lng	        Float	        Longitude measured in degrees.
rooms	        Array	        List of Room objects.

# Additional data models
Model: **Room**
**Parameter**	**Data Type**	**Constraints/Notes**
id	        String	        Required. Room number.
lat	        Float	        Latitude measured in degrees.
lng	        Float	        Longitude measured in degrees.
