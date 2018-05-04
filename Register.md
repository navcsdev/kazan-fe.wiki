Register page with fields:
1. username
2. email
3. password
4. telegramUsername
5. phone_number

Logic:
1. Call api register via cognito
 * If register information exactly then send code to email of user
 * If has error display message
2. User verify code if exactly then redirect to login page
 * If error display error message
 * If user not receive code then user can resend code to email

# Mapping with Cognito Atribute
 * telegramUsername -> nickname