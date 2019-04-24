To access the server, I used Postman 7.0.9 with these requests.  To import to Postman, first save the below as <collection_name>.postman_collection.json.

{
	"info": {
		"_postman_id": "3fdaf0ce-5d5b-4a4a-85ef-028c64721d88",
		"name": "CRUD",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "create",
			"request": {
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"name": "Content-Type",
						"value": "application/json",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "[\n\t{\n\t\t\"firstName\": \"Stephen\",\n\t\t\"lastName\": \"Burgos\",\n\t\t\"zipCode\": \"64132\"\n\t},\n\t{\n\t\t\"firstName\": \"Becca\",\n\t\t\"lastName\": \"Burgos\",\n\t\t\"zipCode\": \"74006\"\n\t},\n\t{\n\t\t\"firstName\": \"Rachel\",\n\t\t\"lastName\": \"Burgos\",\n\t\t\"zipCode\": \"74006\"\n\t}\n]"
				},
				"url": {
					"raw": "http://localhost:3000/logs/account/create/",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"logs",
						"account",
						"create",
						""
					]
				}
			},
			"response": []
		},
		{
			"name": "create dupe",
			"request": {
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"name": "Content-Type",
						"type": "text",
						"value": "application/json"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "[\n\t{\n\t\t\"firstName\": \"Stephen\",\n\t\t\"lastName\": \"Burgos\",\n\t\t\"zipCode\": \"64132\"\n\t},\n\t{\n\t\t\"firstName\": \"Becca\",\n\t\t\"lastName\": \"Burgos\",\n\t\t\"zipCode\": \"74006\"\n\t}\n]"
				},
				"url": {
					"raw": "http://localhost:3000/logs/account/createDupe/",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"logs",
						"account",
						"createDupe",
						""
					]
				}
			},
			"response": []
		},
		{
			"name": "update",
			"request": {
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"name": "Content-Type",
						"type": "text",
						"value": "application/json"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n\t\"firstName\": \"Becca\",\n\t\"lastName\": \"Burgos\",\n\t\"zipCode\": \"28173\"\n}"
				},
				"url": {
					"raw": "http://localhost:3000/logs/account/update/5/",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"logs",
						"account",
						"update",
						"5",
						""
					]
				}
			},
			"response": []
		},
		{
			"name": "delete",
			"request": {
				"method": "DELETE",
				"header": [
					{
						"key": "Content-Type",
						"name": "Content-Type",
						"type": "text",
						"value": "application/json"
					}
				],
				"body": {
					"mode": "raw",
					"raw": ""
				},
				"url": {
					"raw": "http://localhost:3000/logs/account/delete/7",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"logs",
						"account",
						"delete",
						"7"
					]
				}
			},
			"response": []
		},
		{
			"name": "read id",
			"request": {
				"method": "GET",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": ""
				},
				"url": {
					"raw": "http://localhost:3000/logs/account/read/5",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"logs",
						"account",
						"read",
						"5"
					]
				}
			},
			"response": []
		},
		{
			"name": "read all",
			"request": {
				"method": "GET",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": ""
				},
				"url": {
					"raw": "http://localhost:3000/logs/account/readAll/",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "3000",
					"path": [
						"logs",
						"account",
						"readAll",
						""
					]
				}
			},
			"response": []
		}
	]
}