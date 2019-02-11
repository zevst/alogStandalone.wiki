# Launch In Docker
```
docker-compose up -d
```
### The application ALog
* will run on port **8082**
* has 3 POST entry points (**/info**, **/warning**, **/error**)
* has request struct
```golang
type request struct {
	Message string `json:"message"`
}
```
### Example:
**POST** http://localhost:8082/info

Request 
```json
{
	"message": "Hello, ALog!"
}
```
Response
```json
{
	"code": 201,
	"message": "Created"
}
```