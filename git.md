# GIT


## გლობალური კონფიგურაცია

```bash
git config --global user.name "Lasha Bokuchava"
git config --global user.email "your.email@example.com"
```

## ლოკალური კონფიგურაცია

```bash
git config --local user.name "Work Name"
git config --local user.email "work.email@company.com"
```

### გლობალური პარამეტრების სანახავად:

```bash
git config --global --list
```

### ლოკალური პარამეტრების სანახავად

```bash
git config --local --list
```

### ყველა აქტიური პარამეტრის და მათი წყაროს სანახავად
```bash
git config --list --show-origin
```


## Git-ის სტატუსების ცნება

### Untracked (მიუკვლეველი): 
სრულიად ახალი ფაილი, რომელიც ახლახან შექმენით ფოლდერში და Git-მა მის შესახებ ჯერ არაფერი იცის (არ აკვირდება).

### Modified (შეცვლილი): 
უკვე არსებული (წარსულში დაქომიტებული) ფაილი, რომელშიც კოდი შეცვალეთ, მაგრამ ეს ცვლილება ჯერ არ დაგიფიქსირებიათ/შეგინახავთ.

### Staged (Staging Area - მოსამზადებელი ზონა): 
ეს არის შუალედური ეტაპი. ფაილი იღებს ამ სტატუსს მას შემდეგ, რაც გამოიყენებთ git add ბრძანებას. ეს ნიშნავს, რომ Git-მა უკვე "მოინიშნა" ეს ფაილი და მზადაა, რომ შემდეგი დაქომიტებისას (შენახვისას) ისტორიაში შეიტანოს.

### Committed (Git Repository - ლოკალური ბაზა):
ფაილი უსაფრთხოდ არის შენახული Git-ის ლოკალურ ისტორიაში (git commit ბრძანების შემდეგ).


## დაქომიტების" სრული ციკლი
ფაილის შექმნიდან მის საბოლოო დაფიქსირებამდე (ისტორიაში ჩაწერამდე) სტანდარტულად 3 ნაბიჯი გადის:

### სტატუსის შემოწმება 
```bash
git status
```
### ცვლილებების მონიშვნა
გადავსცემთ ფაილებს სამუშაო დირექტორიიდან მოსამზადებელ ზონაში (Staging Area).
```bash
git add script.js        // კონკრეეტული შეცვლილი ფაილის  დამატება
git add .                // ყველა შეცვლილი ფაილის დამატება
```
### ცვლილებების შენახვა / დაქომიტება
```bash
git commit -m "დავამატე ავტორიზაციის ფუნქცია script.js-ში"
```

### სრული დეტალური ისტორია
```bash
git log
```
### კომპაქტური (მოკლე) ვერსი
```bash
git log --oneline
```

## იძულებითი წაშლა
```bash
rm .\file-name\ -Recurse -Force
```
## ფოლდერის შექმნა
```bash
mkdir
```
## ფაილის შექმნა
```bash
ni
```
## ქომიტების გაუქმება
```bash
git reset --soft head~1
git reset --mixed head~1
git reset --hard head~1
```

## ქომიტებს" შორის გადაადგილება
```bash
git checkout
```
## მთავარ შტოზე გადაადგილება
```bash
git switch main
```
## ისტორიიდან ფაილის წამოღება მიმდინარე "ქომიტში"
```bash
git restore --source=90bfcdb main.js
```
## ერთდროულად დამატება და დაქომიტება
```bash
git commit -am "შევცვალე არსებული ფაილები"
```
## ბოლო ქომიტის რედაქტირება
```bash
git commit --amend -m "აქ ვწერ ჩასწორებულ, სწორ მესიჯს"
```
# Untracked ფაილების ამოშლა
## უსაფრთხო რეჟიმი (Dry Run)
```bash
git clean -n
```
## ნამდვილი წაშლა (Force): წაშლის მხოლოდ Untracked ფაილებს:
```bash
git clean -f
```
## ფოლდერებიანად წაშლა:
```bash
git clean -fd
``` 
## ლოკალურ რეპოზიტორიში GitHub-ის მიბმა
```bash
git remote add origin https://github.com/username/api-test.git
``` 
## ლოკალურად "დაქომიტებული" ცვლილებების ატვირთვა GitHub-ზე
```bash
git push -u origin main
``` 