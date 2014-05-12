### Pushing a document via beacon API

```php
function sendToJoola($host, $workspace, $apitoken, $collection, $document) {                                                                              
	$ch = curl_init('http://' . $host . ':8080/beacon/' . $workspace . '/' . $collection . '?APIToken=' . $apitoken);                                                                      
	curl_setopt($ch, CURLOPT_CUSTOMREQUEST, "POST");                                                                     
	curl_setopt($ch, CURLOPT_POSTFIELDS, $document);                                                                  
	curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);                                                                      
	curl_setopt($ch, CURLOPT_HTTPHEADER, array(                                                                          
	    'Content-Type: application/json',                                                                                
	    'Content-Length: ' . strlen($document))                                                                       
	);                                                                                                                   
	 
	$result = curl_exec($ch);
	curl_close($ch);
}
```