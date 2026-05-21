# GitHub i SSH

Repozytorium można wysyłać na GitHub przez adres SSH w formacie:

```bash
git@github.com:USER/REPO.git
```

Przed użyciem SSH należy mieć dodany klucz publiczny do konta GitHub i sprawdzić połączenie poleceniem:

```bash
ssh -T git@github.com
```

By pracować z zdalnym repo trzeba jeszcze wiedzieć że push wysyła dane z lokalnego repo na zdalne,
a pull bierze dane z zdalnego repo do lokalnego.
