1. Login API

Method: Post
url: base_url/login/
payload: {username: xxxx, password: xxxx}
expected response: Cookie and userId

2. Sign Up API

Method: Post
url: base_url/signup/
payload: {username: xxxx, password: xxxx}
expected response: 200 OK, 400 Bad request

3. Query active sessions
Get
base_url/sessions
give me: sorted sessions list

4. add/edit session 
Post
base_url/session/session_id
give me 200 or 400

5. delete session
Delete
same as 4
give me 200 or 400
