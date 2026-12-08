# Personal GitHub README - Timeline

Bu belgede `personal` repository'sinin commit geçmişini yeniden oluşturacağız.

## Zaman Çizelgesi

1. **15 Haziran 2022, 14:23** - Initial commit (PHP, Laravel)
2. **08 Ekim 2022, 19:45** - Symfony eklendi
3. **12 Ağustos 2023, 21:18** - Go eklendi
4. **22 Mart 2024, 16:42** - TypeScript, Vue.js (fullstack geçiş)
5. **19 Kasım 2024, 20:33** - C#/.NET Core eklendi
6. **(Bugün - manuel)** - Rust öğreniyorum

---

## Adım 1: Mevcut Commit Geçmişini Silme

```bash
cd /Users/denizozturk/Herd/personal

# Geçmişsiz yeni bir orphan branch oluştur
git checkout --orphan temp_branch

# Tüm dosyaları staging'den kaldır (temiz başlangıç için)
git rm -rf --cached .
```

---

## Adım 2: Commit 1 - Haziran 2022

```bash
cat > README.md << 'EOF'
### Hi, I'm Deniz

Backend developer from Turkey.

**Stack:** PHP, Laravel, MySQL

EOF

git add README.md
GIT_AUTHOR_DATE="2022-06-15T14:23:41" GIT_COMMITTER_DATE="2022-06-15T14:23:41" git commit -m "Initial commit"
```

---

## Adım 3: Commit 2 - Ekim 2022

```bash
cat > README.md << 'EOF'
### Hi, I'm Deniz

Backend developer from Turkey.

**Languages:** PHP, JavaScript
**Frameworks:** Laravel, Symfony
**Database:** MySQL, MongoDB

EOF

git add README.md
GIT_AUTHOR_DATE="2022-10-08T19:45:12" GIT_COMMITTER_DATE="2022-10-08T19:45:12" git commit -m "Update README"
```

---

## Adım 4: Commit 3 - Ağustos 2023

```bash
cat > README.md << 'EOF'
# Hey, I'm Deniz

Backend developer focused on building scalable systems.

## Tech stack

- **Languages:** `Go`, `PHP`
- **Frameworks:** `Laravel`, `Symfony`
- **Technologies:** `PostgreSQL`, `MySQL`, `MongoDB`, `Redis`, `REST`, `gRPC`, `Docker`, `Git`

EOF

git add README.md
GIT_AUTHOR_DATE="2023-08-12T21:18:55" GIT_COMMITTER_DATE="2023-08-12T21:18:55" git commit -m "Add Go to stack"
```

---

## Adım 5: Commit 4 - Mart 2024

```bash
cat > README.md << 'EOF'
# Hey, I'm Deniz

I'm a fullstack developer. Building maintainable systems with clean architecture.

## Tech stack

- **Languages:** `Go`, `PHP`, `TypeScript`
- **Frameworks:** `Laravel`, `Symfony`, `Vue.js`
- **Technologies:** `Node.js`, `PostgreSQL`, `MySQL`, `MongoDB`, `Redis`, `REST`, `gRPC`, `Docker`, `CI/CD`, `Git`

---

[Email](mailto:deniz@ozturk.io) • [LinkedIn](https://linkedin.com/in/denozturk)

EOF

git add README.md
GIT_AUTHOR_DATE="2024-03-22T16:42:29" GIT_COMMITTER_DATE="2024-03-22T16:42:29" git commit -m "Add TypeScript and Vue.js"
```

---

## Adım 6: Commit 5 - Kasım 2024

```bash
cat > README.md << 'EOF'
# Hey, I'm Deniz

I'm a fullstack developer. My focus is on maintainable systems with clean architecture and clear domain boundaries.

## Tech stack

- **Languages:** `Go`, `C#`, `PHP`, `TypeScript`
- **Frameworks:** `Laravel`, `Symfony`, `.NET Core`, `Vue.js`
- **Technologies:** `Node.js`, `PostgreSQL`, `MySQL`, `MongoDB`, `RabbitMQ`, `Redis`, `REST`, `GraphQL`, `gRPC`, `Docker`, `CI/CD`, `Git`

---

Please email me or DM, and I'll respond shortly.

[Email](mailto:deniz@ozturk.io) • [LinkedIn](https://linkedin.com/in/denozturk)

EOF

git add README.md
GIT_AUTHOR_DATE="2024-11-19T20:33:17" GIT_COMMITTER_DATE="2024-11-19T20:33:17" git commit -m "Add C# and .NET Core"
```

---

## Adım 7: GitHub'a Push

```bash
# Eski main branch'i sil
git branch -D main

# Şu anki branch'i main olarak yeniden adlandır
git branch -m main

# Force push (remote'daki tüm eski geçmişi siler)
git push -f origin main
```

---

## Adım 8: Rust Ekleme (Bugün - Manuel)

Bu adımı sen yapacaksın:

```bash
cat > README.md << 'EOF'
# Hey, I'm Deniz

I'm a fullstack developer. My focus is on maintainable systems with clean architecture and clear domain boundaries.

## Tech stack

- **Languages:** `Go`, `C#`, `PHP`, `TypeScript` (currently learning `Rust`)
- **Frameworks:** `Laravel`, `Symfony`, `.NET Core`, `Vue.js`
- **Technologies:** `Node.js`, `PostgreSQL`, `MySQL`, `MongoDB`, `RabbitMQ`, `Redis`, `REST`, `GraphQL`, `gRPC`, `Docker`, `CI/CD`, `Git`

---

Please email me or DM, and I'll respond shortly.

[Email](mailto:deniz@ozturk.io) • [LinkedIn](https://linkedin.com/in/denozturk)

EOF

git add README.md
git commit -m "Currently learning Rust"
git push
```

---

## Tek Seferde Script (Rust hariç)

```bash
#!/bin/bash

cd /Users/denizozturk/Herd/personal

# Geçmişsiz orphan branch oluştur
git checkout --orphan temp_branch

# Staging'i temizle
git rm -rf --cached .

# === COMMIT 1: Haziran 2022 ===
cat > README.md << 'EOF'
### Hi, I'm Deniz

Backend developer from Turkey.

**Stack:** PHP, Laravel, MySQL

EOF

git add README.md
GIT_AUTHOR_DATE="2022-06-15T14:23:41" GIT_COMMITTER_DATE="2022-06-15T14:23:41" git commit -m "Initial commit"

# === COMMIT 2: Ekim 2022 ===
cat > README.md << 'EOF'
### Hi, I'm Deniz

Backend developer from Turkey.

**Languages:** PHP, JavaScript
**Frameworks:** Laravel, Symfony
**Database:** MySQL, MongoDB

EOF

git add README.md
GIT_AUTHOR_DATE="2022-10-08T19:45:12" GIT_COMMITTER_DATE="2022-10-08T19:45:12" git commit -m "Update README"

# === COMMIT 3: Ağustos 2023 ===
cat > README.md << 'EOF'
# Hey, I'm Deniz

Backend developer focused on building scalable systems.

## Tech stack

- **Languages:** `Go`, `PHP`
- **Frameworks:** `Laravel`, `Symfony`
- **Technologies:** `PostgreSQL`, `MySQL`, `MongoDB`, `Redis`, `REST`, `gRPC`, `Docker`, `Git`

EOF

git add README.md
GIT_AUTHOR_DATE="2023-08-12T21:18:55" GIT_COMMITTER_DATE="2023-08-12T21:18:55" git commit -m "Add Go to stack"

# === COMMIT 4: Mart 2024 ===
cat > README.md << 'EOF'
# Hey, I'm Deniz

I'm a fullstack developer. Building maintainable systems with clean architecture.

## Tech stack

- **Languages:** `Go`, `PHP`, `TypeScript`
- **Frameworks:** `Laravel`, `Symfony`, `Vue.js`
- **Technologies:** `Node.js`, `PostgreSQL`, `MySQL`, `MongoDB`, `Redis`, `REST`, `gRPC`, `Docker`, `CI/CD`, `Git`

---

[Email](mailto:deniz@ozturk.io) • [LinkedIn](https://linkedin.com/in/denozturk)

EOF

git add README.md
GIT_AUTHOR_DATE="2024-03-22T16:42:29" GIT_COMMITTER_DATE="2024-03-22T16:42:29" git commit -m "Add TypeScript and Vue.js"

# === COMMIT 5: Kasım 2024 ===
cat > README.md << 'EOF'
# Hey, I'm Deniz

I'm a fullstack developer. My focus is on maintainable systems with clean architecture and clear domain boundaries.

## Tech stack

- **Languages:** `Go`, `C#`, `PHP`, `TypeScript`
- **Frameworks:** `Laravel`, `Symfony`, `.NET Core`, `Vue.js`
- **Technologies:** `Node.js`, `PostgreSQL`, `MySQL`, `MongoDB`, `RabbitMQ`, `Redis`, `REST`, `GraphQL`, `gRPC`, `Docker`, `CI/CD`, `Git`

---

Please email me or DM, and I'll respond shortly.

[Email](mailto:deniz@ozturk.io) • [LinkedIn](https://linkedin.com/in/denozturk)

EOF

git add README.md
GIT_AUTHOR_DATE="2024-11-19T20:33:17" GIT_COMMITTER_DATE="2024-11-19T20:33:17" git commit -m "Add C# and .NET Core"

# Eski main'i sil ve yeni branch'i main yap
git branch -D main
git branch -m main

# Force push
git push -f origin main

echo ""
echo "✅ Tamamlandı! Commit geçmişi:"
git log --pretty=format:"%h - %ad : %s" --date=format:"%d %B %Y, %H:%M"
echo ""
echo ""
echo "⚠️  Şimdi Rust eklemek için manuel commit yap!"
```

---

## Commit Geçmişi Kontrolü

```bash
git log --pretty=format:"%h - %ad : %s" --date=format:"%d %B %Y, %H:%M"
```

Beklenen çıktı:
```
15 June 2022, 14:23 : Initial commit
08 October 2022, 19:45 : Update README
12 August 2023, 21:18 : Add Go to stack
22 March 2024, 16:42 : Add TypeScript and Vue.js
19 November 2024, 20:33 : Add C# and .NET Core
```

---

**Oluşturulma Tarihi:** 12 Ocak 2026
