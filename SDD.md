PROCEDURE Login(username, password)

    INPUT: username (String), password (String)
    OUTPUT: LoginSuccess OR ErrorMessage

    IF username IS EMPTY OR password IS EMPTY THEN
        RETURN "Error: Username and password are required"
    END IF

    userRecord <- SearchUser(username)

    IF userRecord EXISTS THEN

        IF VerifyPassword(password, userRecord.password) THEN
            RETURN "Login Successful"
        ELSE
            RETURN "Error: Incorrect password"
        END IF

    ELSE
        RETURN "Error: Username not found"
    END IF

END PROCEDURE# 
# Software Design Document
## Project: Inventory Management System for He&She Café
### Module: User Login (PDL)
**PROCEDURE Login(username, password)**
INPUT: username (String), password (String)
OUTPUT: LoginSuccess OR ErrorMessage
IF username IS EMPTY OR password IS EMPTY THEN
    RETURN "Error: Username and password are required"
END IF
userRecord <- SearchUser(username)
IF userRecord EXISTS THEN
    IF VerifyPassword(password, userRecord.password) THEN
        RETURN "Login Successful"
    ELSE
        RETURN "Error: Incorrect password"
    END IF
ELSE
    RETURN "Error: Username not found"
END IF
END PROCEDURE