# User Model

## Chiffrement des données:
> Nous utiliserons le module **Django Cryptography** pour chiffrer les données personnelles (sensibles ou non sensibles) des utilisateurs.

### installation: 
```sh
pip install django-cryptography
```
### Usage:
```py
from django.db import models
from django_cryptography.fields import encrypt

class MyModel(models.Model):
    pseudo = models.Charfield(max_length=50) # Non encrypté
    sensitive_data = encrypt(models.Charfield(max_length=50))
```
