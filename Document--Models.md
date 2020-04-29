|Table Name:  | QR_CODES  |   |
|---|---|---|
|**Data Model**: | ***QRCode*** | |
| **Parameters**  | **Data Type**  | **Constraints/Notes**  |
|  id (PrimaryKey) |   String|  Required. Reference to location of QR sign on campus. |
|   name (SortKey)| String  |  Name of location. |
|   lat| Float  |  Latitude measured in degrees. Latitude of QR sign. |
|   lng| Float  |  Longitude measured in degrees. Longitude of QR sign. |

#
|Table Name:  | Buildings  |   |
|---|---|---|
|**Data Model**: | ***Building*** | |
| **Parameters**  | **Data Type**  | **Constraints/Notes**  |
|  id (PrimaryKey)|   String|  Required. Building Code (eg: LB2) |
|   name (SortKey)| String  |  Required. Building name (eg: Library 2) |
|   lat| Float  |  Latitude measured in degrees. |
|   lng| Float  |  Longitude measured in degrees. |
|   rooms| Array  |  List of _**Room**_ objects. |
#
**Additional Data Model**
|Table Name:  | Buildings  |   |
|---|---|---|
|**Data Model**: | ***Room*** | |
| **Parameters**  | **Data Type**  | **Constraints/Notes**  |
|  id |   String|  Required. Room number. |
|   lat| Float  |  Latitude measured in degrees. |
|   lng| Float  |  Longitude measured in degrees. |