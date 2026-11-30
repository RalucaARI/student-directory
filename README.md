# Student Directory

Exercițiu de aprofundare - Cursurile 7-8, Tehnologii Web

## Instalare și pornire

Versiuni utilizate:
- Python 3.13.0
- Django 5.2.19

Comenzi pentru instalare și rulare în Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py check
python manage.py migrate
python manage.py runserver
```

## E1. Analiza structurii proiectului

| Fișier | Rol |
| --- | --- |
| config/settings.py | Conține setările proiectului Django, aplicațiile instalate și configurația bazei de date. |
| config/urls.py | Conține rutele principale ale proiectului și face legătura cu rutele aplicației students. |
| students/urls.py | Asociază fiecare adresă URL cu funcția corespunzătoare din views.py. |
| students/views.py | Conține funcțiile care prelucrează cererile HTTP și returnează răspunsurile. |
| students/tests.py | Conține testele automate ale aplicației. |

### Prelucrarea unei cereri HTTP

Clientul trimite o cerere HTTP către server. Django verifică adresa URL în config/urls.py și apoi în students/urls.py. După identificarea rutei, este executată funcția corespunzătoare din views.py. Aceasta prelucrează cererea și trimite răspunsul către client.

## E2. Completarea serviciului REST

Am completat cele șase secțiuni TODO din proiect.

- Am implementat funcția student_detail(), care caută un student după ID în lista STUDENTS.
- Am implementat funcția health(), care verifică starea serviciului.
- Am utilizat decoratorul @require_GET pentru a permite doar cereri GET către lista studenților.
- Am adăugat rutele corespunzătoare în students/urls.py.
- Am adăugat testul automat pentru endpoint-ul health.

## E3. Testarea serviciului REST

Am verificat cererile GET în browser, iar cererea POST prin Django Test Client.

| Cerere HTTP | Rezultat așteptat | Răspuns observat |
| --- | --- | --- |
| GET /api/students/ | 200 | Lista celor doi studenți |
| GET /api/students/2/ | 200 | Radu Ionescu |
| GET /api/students/999/ | 404 | Student not found |
| GET /api/health/ | 200 | {"status": "ok"} |
| POST /api/students/ | 405 | Method Not Allowed (405) |

### Teste automate

Comanda utilizată:

```powershell
python manage.py test students
```

Rezultatul obținut:

```text
Found 2 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
..
----------------------------------------------------------------------
Ran 2 tests in 0.004s

OK
Destroying test database for alias 'default'...
```

Ambele teste au fost executate cu succes.

### Verificarea metodei POST

Rezultatul obținut prin Django Test Client:

```text
Method Not Allowed (POST): /api/students/
405
```
### Verificarea cererilor GET

Am verificat cele patru endpoint-uri atât în browser, cât și prin Django Test Client.

Rezultatele obținute:

```text
/api/students/ 200 {'items': [{'id': 1, 'name': 'Ana Popescu', 'year': 3}, {'id': 2, 'name': 'Radu Ionescu', 'year': 3}]}
/api/students/2/ 200 {'id': 2, 'name': 'Radu Ionescu', 'year': 3}
Not Found: /api/students/999/
/api/students/999/ 404 {'detail': 'Student not found'}
/api/health/ 200 {'status': 'ok'}
```

Rezultatele corespund comportamentului așteptat pentru fiecare endpoint.

## E4. Explicarea soluției

### a. De ce este utilizată metoda HTTP GET pentru obținerea informațiilor despre studenți?

Metoda GET este utilizată deoarece dorim doar să obținem informațiile despre studenți, fără să modificăm datele existente.

### b. Care este diferența dintre HttpResponse și JsonResponse în Django?

HttpResponse permite returnarea unui răspuns HTTP, de exemplu text sau HTML. JsonResponse transformă datele în format JSON și este util pentru serviciile REST.

### c. Cum identifică Django funcția care trebuie executată pentru un anumit URL?

Django caută adresa în fișierele urls.py. Fiecare rută este asociată unei funcții din views.py, care este executată atunci când adresa este accesată.

### d. De ce este potrivit codul HTTP 404 atunci când studentul solicitat nu există?

Codul 404 indică faptul că resursa solicitată nu a fost găsită. Dacă studentul cu ID-ul respectiv nu există în lista STUDENTS, serverul returnează acest cod.

## Declararea utilizării inteligenței artificiale

Am utilizat ChatGPT pentru a înțelege cerințele, pentru corectarea unor erori și pentru reformularea unor părți din documentației.