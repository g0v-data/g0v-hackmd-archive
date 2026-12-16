import hashlib, pefile
data = open(r"C:\Samples\19b2a7efbdd71b4c79d15d2b32fd9330e3ae7336f72d4c3fe4b612f86030663b.bin", "rb").read()
print("MD5:", hashlib.md5(data).hexdigest())
print("SHA1:", hashlib.sha1(data).hexdigest())
print("SHA256:", hashlib.sha256(data).hexdigest())
pe = pefile.PE(data=data)
print("ImpHash:", pe.get_imphash())