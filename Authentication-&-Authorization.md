### Authentication with usage example

#### 1. send a POST to api/oauth/token
	Header:
		Authorization: Basic + Base64'd client_id:client_secret
		for example:
			client_id = web-gamenation
			client_secret = 123456
			Authorization: Basic d2ViLWdhbWVuYXRpb246MTIzNDU2


	Body:
		username: username
		password: password
		grant_type: password

	Result (example):
		{
		  "access_token": "d7c6f7bc-5d38-45e3-97ab-59d21a8e2a9c",
		  "token_type": "bearer",
		  "refresh_token": "0864ca1e-6a78-4410-ad8f-6257b28741fc",
		  "expires_in": 43199,
		  "scope": "write"
		}

#### 2. From now on use the token in the header to authenticate the requests
	Header:
		Authorization: Bearer d7c6f7bc-5d38-45e3-97ab-59d21a8e2a9c

#### Full example:
![](https://github.com/vdhwouter/GameNation/raw/master/readme-files/auth.gif)