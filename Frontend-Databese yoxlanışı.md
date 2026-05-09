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
# Test Cases

## 3. Profildəki məlumatları dəyişdirmək

### Description
Soyadımı dəyişərək profilimi yenilədim.

### Steps
1. Simplifai frontend-də profile hissəsinə keçid etdim.
2. Adımı olduğu kimi saxladım. Lakin soyadımı dəyişdim.
3. Yalnış nömrə formatı yazdım. Belə ki nömrənin prefiks hissəsi yox idi.
4. “Send code” buttonuna basdım.
5. E-mail-i olduğu kimi saxladım.
6. “Save changes” buttonuna basdım.

### Expected Result
Profilim uğurla yenilənməlidir.

### Actual Result
“Profile updated successfully!” bildirişi ekranda göründü.

### Database Validation
Supabase SQL-də “last_name” Musayeva olan profili axtardım.

```sql
Select * From profiles where last_name = 'Musayeva';
2ca021f4-c85d-418f-89e4-4aa38605f9f2 id-ə məxsus istifadəçi var.
## 4. Profildəki məlumatları dəyişdirmək

### Description
Soyadımı dəyişərək profilimi yenilədim.

### Steps
1. Simplifai frontend-də profile hissəsinə keçid etdim.  
2. Adımı olduğu kimi saxladım. Lakin soyadımı dəyişdim. Soyad hissəsinə ədəd daxil etdim.  
3. Yalnış nömrə formatı yazdım. Belə ki nömrənin prefiks hissəsi yox idi.  
4. “Send code” buttonuna basdım.  
5. E-mail-i olduğu kimi saxladım.  
6. “Save changes” buttonuna basdım.  

### Expected Result
Ekranda error mesajı görünməlidir. Çünki string məlumat daxil etməli olduğum xanaya number daxil etdim.

### Actual Result
“Profile updated successfully!” bildirişi ekranda göründü.

### Database Validation
Supabase SQL-də “last_name” 12 olan profili axtardım.

```sql
Select * From profiles where last_name ='12';
## 5. Dashboard-da yeni tətbiq yaratmaq

### Description
Düzgün məlumatlarla tətbiq yaratmağa çalışmaq.

### Steps
1. Simplifai frontend-də Dashboard hissəsinə keçid etdim.  
2. “Create your first application” buttonuna klik etdim.  
3. Açılan pəncərədə e-mail və telefon nömrəmi qeyd etdim.  
4. “Choose” buttonuna klik etdim.  
5. Açılan pəncərədə “Browse file” hissəsinə bir şəkil yerləşdirdim.  
6. “Submit passport to review” klik etdim.  
7. Açılan pəncərədə bütün məlumatları düzgün şəkildə daxil etdim.  
8. “Approve” düyməsinə klik etdim.  

### Expected Result
Bu məlumatlar əsasında application yaradılmalıdır.

### Actual Result
Bu məlumatlar əsasında “My Passport” application yaradıldı.

### Database Validation
Supabase SQL-də telefon nömrəm vasitəsilə yaratdığım tətbiqi axtardım.

```sql
Select * From applications where phone='+994515688215';
214cfb5c-da24-4ff9-88fb-9503e6e70f9b id-ə məxsus tətbiq var.
## 6. Dashboard-da yeni tətbiq yaratmaq

### Description
Yanlış məlumat formatı ilə tətbiq yaratmağa çalışmaq.

### Steps
1. Simplifai frontend-də Dashboard hissəsinə keçid etdim.  
2. “Create your first application” buttonuna klik etdim.  
3. Açılan pəncərədə e-mail və telefon nömrəmi qeyd etdim.  
4. “Choose” buttonuna klik etdim.  
5. Açılan pəncərədə “Browse file” hissəsinə bir şəkil yerləşdirdim.  
6. “Submit passport to review” klik etdim.  
7. Açılan pəncərədə first name,last name hissəsinə ədəd daxil etdim. Tarix yazılmalı olan hissələri isə boş buraxdım.  
8. “Approve” düyməsinə klik etdim.  

### Expected Result
Ekranda error mesajı görünməlidir. Çünki “string” məlumat tələb edən sahəyə “number” daxil etdim və bir neçə xananı boş buraxdım.

### Actual Result
Bu məlumatlar əsasında “My Passport” application yaradıldı.

### Database Validation
Supabase SQL-də tətbiqi yaratdığım tarix vasitəsilə axtardım.

```sql
Select * From applications where created_at='2026-05-09 03:41:25.308414+00';
70767832-788d-4b04-bd79-6ed3666f653d id-ə məxsus tətbiq yaradıldı.
## 7. “History” bölməsində tətbiqə aid məlumatların boş qalan hissələrini doldurmaq

### Description
Tətbiqdə çatışmayan məlumatların yazılması.

### Steps
1. Simplifai frontend-də “History” hissəsinə keçid etdim.  
2. Yaratdığım tətbiqin sağ hissəsində “Continue”-a klik etdim.  
3. Tətbiqin məlumatları ətraflı şəkildə ekranda göründü.  
4. Bu hissədə boş qalan tarixləri yazdım.  
5. “Save Data” buttonuna klik etdim.  

### Expected Result
Məlumatlar yadda saxlanılmalıdır.

### Actual Result
“Successfully Saved!” bildirişi ekranda göründü.
### Database Validation
Supabase SQL-də tətbiqi e-mail vasitəsilə axtardım.

```sql
Select * From applications where email= 'abusovaselcan@gmail.com';
d32bee81-be68-4e42-9bf9-04817f5b2ad3 id-ə məxsus tətbiq var və məlumatlar yenilənib.
## 8. “Logout” modulu vasitəsilə hesabdan çıxış etmək

### Description
Hesabımdan çıxış edib,yenidən daxil olmaq.

### Steps
1. Hesabımdan “Logout” vasitəsilə çıxış etdim.  
2. “Login” hissəsində e-mail sahəsinə “@gmail.com” yazdım və şifrə daxil etdim.  

### Expected Result
Ekranda “düzgün məlumatlar daxil et” bildirişi görünməlidir.

### Actual Result
“Please enter a valid email address” ekranda göründü.

### Database Validation
Supabase SQL-də “first_name” Selcan olan profili axtardım.

```sql
Select * From profiles where first_name = 'Selcan';
2ca021f4-c85d-418f-89e4-4aa38605f9f2 id-ə məxsus istifadəçi sistemə daxil ola bilmədi,çünki yanlış e-mail ilə daxil olmağa çalışmışdım.
## 9. “Sign up” vasitəsilə yeni hesab yaratmaq

### Description
Düzgün məlumatlarla qeydiyyatdan keçmək.

### Steps
1. First name və Last name “string” formatında daxil etdim.  
2. Düzgün e-mail,telefon nömrəsi və şifrə(şifrənin təkrarını) yazdım.  
3. “Create account” klik etdim.  

### Expected Result
Düzgün məlumatlarla hesab yardılmalıdır.

### Actual Result
Hesab uğurla yaradıldı.

### Database Validation
Supabase SQL-də telefon nömrəsi vasitəsilə profilimi axtardım.

```sql
Select * From profiles where phone= '+994515688215';
2ca021f4-c85d-418f-89e4-4aa38605f9f2 id-ə məxsus istifadəçi var.
## 10. “Sign up” vasitəsilə yeni hesab yaratmaq

### Description
Düzgün məlumatlarla qeydiyyatdan keçmək.

### Steps
1. First name və Last name “string” formatında daxil etdim.  
2. Düzgün e-mail və şifrə (şifrənin təkrarını) yazdım.  
3. Telefon nömrəsini string formatda daxil etdim.  

### Expected Result
Ekranda “düzgün telefon nömrəsi daxil edin” bildirişi görünməlidir.

### Actual Result
“Enter a valid phone (e.g. +994XXXXXXXXX)” ekranda göründü.

### Database Validation
Supabase SQL-də telefon nömrəsi vasitəsilə profilimi axtardım.

```sql
Select * From profiles where phone= 'salam';
2ca021f4-c85d-418f-89e4-4aa38605f9f2 id-ə məxsus istifadəçi sistemdə yoxdur, çünki yanlış telefon nömrəsi ilə qeydiyyatdan keçməyə çalışmışdım.
