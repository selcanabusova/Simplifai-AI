# Test Cases

## 1. Sign in with Google

**Description:**  
Google hesabı vasitəsilə Simplifai-a daxil olmaq.

**Steps:**  
1. "Sign in with Google" buttonuna klik et.  
2. Düzgün Google hesabı seçərək daxil ol.  

**Expected Result:**  
Hesaba uğurla daxil oldunuz.

**Actual Result:**  
- Hesaba uğurla daxil oldum.
- # Database

## Query 1


Supabase Sql-də “first name” Selcan olan profili axtardım.
Select * From profiles where first_name = 'Selcan';
2ca021f4-c85d-418f-89e4-4aa38605f9f2 id-ə məxsus istifadəçi var.

---

## 2. Yanlış password vasitəsilə account-a daxil olmaq

**Description:**  
Düzgün e-mail və yanlış şifrə daxil edərək hesaba daxil olmağa cəhd.

**Steps:**  
1. Əsas səhifədə düzgün e-mail daxil et: `abusovaselcan@gmail.com`  
2. Yanlış şifrə daxil et: `'`  
3. "Log in" buttonuna klik et.  

**Expected Result:**  
Error mesajı ekranda görünməlidir.

**Actual Result:**  
- Hesaba uğurla daxil oldum.  
- “Invalid login credentials” bildirişi ekranda göründü.  

---

# Database

## Query 2
Supabase Sql-də “first name” Selcan olan profili axtardım.
Select * From profiles where first_name = 'Selcan';
2ca021f4-c85d-418f-89e4-4aa38605f9f2 id-ə məxsus istifadəçi sistemə daxil ola bilmədi,çünki yanlış şifrə ilə daxil olmağa çalışmışdım.



**Sorğu:**  
```sql
Select * From profiles where first_name = 'Selcan';
