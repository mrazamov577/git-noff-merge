# No-FF merge loyihasi


Git laboratoriya ishi — merge va rebase usullari.

--no-ff parametri FF mumkin bo'lsa ham majburan merge commit yaratadi va feature tarixini alohida guruh sifatida saqlaydi.

## Asosiy buyruqlar

```bash
git merge --no-ff feature -m "Merge branch feature (no-ff)"
git log --merges --oneline
git cat-file -p HEAD     # 2 ta parent
```

## Tarix

```
*   9a25030 Merge branch feature (no-ff)
|\  
| * 6ce783e feature: logout qo’shildi
| * 302c08b feature: login qo’shildi
|/  
* 6615b10 Initial commit
```
