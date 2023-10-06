# First steps

## Requirements
Required is Python 3.11, older version will probably work and LanisAPI installed with `$ pip install lanisapi`.

Recommended is also `rich` for a better print() with colours. Install it with `$ pip install rich` and import it with `from rich import print`.

## Example code

```python
from lanisapi import LanisClient

def main():
    client = LanisClient("schoolid", "name.lastname", "password")
    client.authenticate()
    print(client.get_substitution_plan())
    client.logout()
    
if __name__ == "__main__":
    main()
```

1. First you initialise the LanisClient class with the school id, you can find it in the url at `?i=` (https://start.schulportal.hessen.de/?i=SCHOOLID) and then you put your credentials in.
2. Then you log in with authenticate().
3. Then we print the current substitution plan.
4. We log out. (I think you don't need to do this after every session)

## Report not working schools or errors
This is very important, especially reporting not working schools, you need to do this so the library can support anyone.
