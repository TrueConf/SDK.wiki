`enum VS_UserLoggedin_Result {`

    `USER_LOGGEDIN_OK, // 0 - login successful, otherwise error code`

    `USER_ALREADY_LOGGEDIN, // answer on CheckUserLoginStatus_Method, if current CID is already authorized at TransportRouter`

    `NO_USER_LOGGEDIN, // answer on CheckUserLoginStatus_Method, if current CID is not authorized at TransportRouter - can try to login`

    `ACCESS_DENIED, // incorrect password or other problems with DB`

    `SILENT_REJECT_LOGIN, // client shouldn't show error to user (example: incorrect AutoLoginKey)`

    `LICENSE_USER_LIMIT, // license restriction of online users reached, server cannot login you`

    `USER_DISABLED, // user exist, but he is disabled to use this server`

    `RETRY_LOGIN, // client should retry login after timeout (value in container or default), due to server busy or other server problems`

    `INVALID_CLIENT_TYPE, // user cannot login using this client app (should use other type of client app)`

    `SESSION_WAIT,       // user waits email with link or code to confirm registration`

    `USER_PASSWORD_EXPIRED = 65213    // user password expired`

`};` 
