# questionare
This is an App made as Questionare app for any survey that has analog readings
Prerequirements:
1- have python3
2- execute these commands
pip3 install flask 
pip3 intall qrcode
3- you can replcae (private key and certificate by replacing your_cert.pem,your_key.pem)
Configure the admin credentials and Flask secret via environment variables:

- ADMIN_USERNAME: username for login
- ADMIN_PASSWORD: password for login
- SECRET_KEY: secret key for Flask sessions
features:
1- can read any question from slider titles
2- can obtain the ssl over http
3- it has QRcodes to be easily accessed
# questionare
