# Лабораторна робота №3

Леонов Андрій, група 535

## Тема роботи

Структура файлової системи ОС Linux. Робота з файлами та каталогами. Пристрої Linux. Типи файлів.

## Мета роботи

Ознайомитись з поняттям прав доступу до ОС Linux, а також з привілеями. Навчитися змінювати права доступу та власника файлів та каталогів. Вивчити основні механізми керування користувачами.

## Хід роботи

Для початку переглянув вміст файлу /etc/passwd за допомогою команди:

cat /etc/passwd

У цьому файлі зберігається інформація про користувачів системи. Кожен рядок містить ім'я користувача, поле пароля, UID, GID, додаткову інформацію, домашній каталог та командну оболонку. Символ x у полі пароля означає, що інформація про пароль зберігається у файлі /etc/shadow.

Окрім root та andrii, у системі присутні псевдокористувачі daemon, bin, sys, www-data, nobody. Вони використовуються для роботи системних служб. Визначити їх можна за UID, призначенням облікового запису та командною оболонкою.

![passwd](screenshots/lab3-01-passwd.png)

Рисунок 1 – вміст файлу /etc/passwd

Переглянув інформацію про групи:

cat /etc/group

Файл містить назву групи, поле пароля, GID та перелік явно зазначених учасників групи.

![group](screenshots/lab3-01-group.png)

Рисунок 2 – вміст файлу /etc/group

UID є числовим ідентифікатором користувача. Для його визначення використав такі команди:

id

id -u

id -u root

id -u daemon

grep -E '^(UID_MIN|UID_MAX|SYS_UID_MIN|SYS_UID_MAX)' /etc/login.defs

UID 0 належить суперкористувачу root. Діапазони 1–99 та 100–999 зазвичай використовуються для системних користувачів. У моїй системі для звичайних користувачів встановлено діапазон 1000–60000. UID 65534 належить користувачу nobody.

Мій обліковий запис має UID 1000, root – 0, daemon – 1.

![UID](screenshots/lab3-02-uid.png)

Рисунок 3 – визначення UID користувачів

GID – числовий ідентифікатор групи. Для його визначення виконав:

id -g

id -gn

id -g root

id -g daemon

id -G

grep -E '^(GID_MIN|GID_MAX|SYS_GID_MIN|SYS_GID_MAX)' /etc/login.defs

GID моєї основної групи становить 1000. Діапазон звичайних груп у системі – від 1000 до 60000.

![GID](screenshots/lab3-03-gid.png)

Рисунок 4 – визначення GID

Для визначення належності користувачів до груп використав команди groups, id та getent.

groups

groups andrii

groups root

id -Gn andrii

getent group sudo

getent group adm

getent group users

Користувач andrii входить до груп andrii, adm, cdrom, sudo, dip, plugdev, users, lpadmin та lxd.

![groups](screenshots/lab3-04-groups.png)

Рисунок 5 – перегляд груп користувачів

Далі створив нового користувача labuser.

sudo adduser labuser

id labuser

getent passwd labuser

ls -ld /home/labuser

Під час створення вказав пароль та ім'я користувача. Автоматично було створено домашній каталог /home/labuser та групу labuser. Значення UID та GID становлять 1001.

![adduser](screenshots/lab3-05-adduser.png)

Рисунок 6 – створення користувача labuser

Для створення ще одного користувача використав команду useradd.

sudo useradd -m -s /bin/bash -c "Test User" testuser

sudo passwd testuser

id testuser

getent passwd testuser

ls -ld /home/testuser

Ключ -m створює домашній каталог, -s задає командну оболонку, -c дозволяє вказати додаткову інформацію про користувача. Також можна використовувати -u для встановлення UID, -g для основної групи, -G для додаткових груп та -d для зазначення домашнього каталогу.

Створений користувач testuser отримав UID та GID 1002.

![useradd](screenshots/lab3-05-useradd.png)

Рисунок 7 – створення користувача testuser

Змінив ім'я користувача testuser на newuser. Також змінив назву групи та домашнього каталогу.

sudo usermod -l newuser testuser

sudo usermod -d /home/newuser -m newuser

sudo groupmod -n newuser testuser

id newuser

getent passwd newuser

getent passwd testuser

ls -ld /home/newuser

Після перейменування значення UID та GID не змінилися.

![usermod](screenshots/lab3-06-usermod.png)

Рисунок 8 – зміна імені користувача

Переглянув вміст каталогу /etc/skel.

ls -la /etc/skel

sudo ls -la /home/newuser

sudo ls -la /home/labuser

sudo useradd -D

Каталог /etc/skel використовується як шаблон домашнього каталогу нового користувача. У ньому знаходяться файли .bashrc, .bash_logout та .profile. Вони містять налаштування командної оболонки, команди виходу з login-оболонки Bash та налаштування середовища користувача.

Порівняв вміст /etc/skel з домашніми каталогами створених користувачів. Усі три файли присутні в обох каталогах.

![skel](screenshots/lab3-07-skel.png)

Рисунок 9 – вміст каталогу /etc/skel

Видалив користувача newuser за допомогою команди userdel.

sudo userdel -r newuser

getent passwd newuser

id newuser

ls -ld /home/newuser

ls -l /var/mail/newuser

Ключ -r дозволяє видалити домашній каталог та поштову скриньку разом з обліковим записом. У моєму випадку поштова скринька була відсутня. Після виконання команди користувач та його домашній каталог відсутні в системі.

![userdel](screenshots/lab3-08-userdel.png)

Рисунок 10 – видалення користувача newuser

На прикладі користувача labuser перевірив блокування та розблокування пароля.

sudo passwd -S labuser

sudo passwd -l labuser

sudo passwd -S labuser

sudo passwd -u labuser

sudo passwd -S labuser

sudo usermod -L labuser

sudo passwd -S labuser

sudo usermod -U labuser

sudo passwd -S labuser

Для блокування використовуються ключі -l команди passwd та -L команди usermod, для розблокування – -u та -U відповідно.

Під час перевірки стан P змінювався на L, після розблокування знову відображався P. Стан P означає наявність пароля, L – заблокований пароль, NP – відсутність пароля. Блокування пароля не забороняє всі можливі способи входу до системи.

![passwd lock](screenshots/lab3-09-lock-unlock.png)

Рисунок 11 – блокування та розблокування пароля

Видалив пароль користувача labuser та встановив вимогу його зміни під час наступного входу.

sudo passwd -d labuser

sudo passwd -S labuser

sudo passwd -e labuser

sudo chage -l labuser

sudo passwd labuser

sudo passwd -S labuser

Після виконання passwd -d стан пароля змінився на NP. Команда passwd -e встановила вимогу зміни пароля. Можливість входу без пароля залежить від налаштувань PAM.

Після перевірки повторно встановив пароль користувача.

![passwd](screenshots/lab3-10-password.png)

Рисунок 12 – видалення та зміна пароля

Переглянув розширену інформацію про файли та каталоги.

ls -l /home

ls -ld /home/andrii

ls -la /etc/skel

У результаті відображається тип файлу, права доступу, кількість жорстких посилань, власник, група, розмір у байтах, дата останньої модифікації та назва.

Ключ -l відповідає за розширений формат, -d виводить інформацію про сам каталог, -a дозволяє переглядати приховані файли.

![ls](screenshots/lab3-11-ls.png)

Рисунок 13 – розширена інформація про каталоги

Для роботи з правами доступу створив каталог lab3_permissions, файл test.txt та каталог testdir.

mkdir -p ~/lab3_permissions

cd ~/lab3_permissions

touch test.txt

mkdir testdir

ls -la

У Linux права доступу визначаються окремо для власника (u), групи (g) та інших користувачів (o). Позначення a використовується для всіх категорій одночасно.

r – читання (4);

w – запис (2);

x – виконання (1);

знак дефіса – відсутність права (0).

Для каталогів читання дозволяє переглядати назви файлів, запис – змінювати записи каталогу за наявності необхідних прав, виконання – здійснювати доступ до його вмісту.

Створений файл отримав права 664, каталог – 775.

![permissions](screenshots/lab3-12-permissions.png)

Рисунок 14 – створення файлу та каталогу

Перевірив власника файлу test.txt, його групу та ідентифікатори користувачів.

whoami

id

id labuser

ls -l test.txt

stat -c 'Owner: %U (%u), Group: %G (%g), Permissions: %A (%a)' test.txt

При визначенні прав доступу спочатку перевіряється, чи є користувач власником файлу. Якщо ні, перевіряється належність до групи-власника. Якщо користувач не входить до цієї групи, застосовуються права інших користувачів.

Власником та групою файлу test.txt є andrii.

![access](screenshots/lab3-13-access.png)

Рисунок 15 – перевірка власника та прав доступу до файлу

Для зміни власника файлу використав chown, для зміни групи – chgrp, для зміни прав доступу – chmod.

sudo chown labuser test.txt

ls -l test.txt

sudo chgrp labuser test.txt

ls -l test.txt

sudo chmod u+x test.txt

ls -l test.txt

sudo chmod g-w test.txt

ls -l test.txt

sudo chmod o-r test.txt

ls -l test.txt

sudo chown andrii:andrii test.txt

ls -l test.txt

Додав право виконання для власника, забрав право запису для групи та читання для інших користувачів. Права доступу змінювалися з 664 на 764, 744 та 740.

Наприкінці повернув початкового власника та групу файлу.

![chmod](screenshots/lab3-14-chown-chmod.png)

Рисунок 16 – зміна власника та прав доступу

Встановив права доступу у восьмеричному форматі.

chmod 644 test.txt

ls -l test.txt

chmod 755 test.txt

ls -l test.txt

chmod 600 test.txt

ls -l test.txt

chmod 750 testdir

ls -ld testdir

Наприклад, права 755 означають, що власник має права читання, запису та виконання (4+2+1), а група та інші користувачі – читання та виконання (4+1).

Перевірив роботу umask:

umask

umask -S

umask 022

touch mask022.txt

mkdir dir022

ls -ld mask022.txt dir022

umask 077

touch mask077.txt

mkdir dir077

ls -ld mask077.txt dir077

umask 002

umask

umask визначає права, які виключаються при створенні нових файлів та каталогів.

При значенні 022 створений файл отримав права 644, каталог – 755. При значенні 077 файл отримав права 600, каталог – 700.

Після перевірки повернув початкове значення 0002.

![umask](screenshots/lab3-15-umask.png)

Рисунок 17 – встановлення прав доступу та перевірка umask

Окрім звичайних прав доступу, у Linux існують спеціальні атрибути Sticky bit, SUID та SGID.

Sticky bit обмежує видалення та перейменування чужих файлів у спільному каталозі. SUID дозволяє виконуваній програмі працювати з ефективним UID її власника. SGID працює аналогічно для GID, а у випадку каталогів забезпечує успадкування групи новими файлами.

Створив тестові файли та каталоги для перевірки цих атрибутів.

mkdir sticky_dir

chmod 1777 sticky_dir

ls -ld sticky_dir

ls -ld /tmp

touch suid_file

chmod 4755 suid_file

ls -l suid_file

ls -l /usr/bin/passwd

touch sgid_file

chmod 2755 sgid_file

ls -l sgid_file

mkdir sgid_dir

chmod 2775 sgid_dir

ls -ld sgid_dir

stat -c '%A %a %n' sticky_dir suid_file sgid_file sgid_dir

У результаті отримав:

sticky_dir – 1777 (drwxrwxrwt);

suid_file – 4755 (-rwsr-xr-x);

sgid_file – 2755 (-rwxr-sr-x);

sgid_dir – 2775 (drwxrwsr-x).

Прикладом використання Sticky bit є системний каталог /tmp, а SUID – програма /usr/bin/passwd. На порожніх тестових файлах перевірив встановлення самих атрибутів.

![special bits](screenshots/lab3-16-special-bits.png)

Рисунок 18 – встановлення Sticky bit, SUID та SGID

Створив командний скрипт script.sh.

printf '#!/bin/bash\necho "Laboratory work 3"\nwhoami\n' > script.sh

cat script.sh

ls -l script.sh

chmod u+x script.sh

ls -l script.sh

./script.sh

file script.sh

stat -c '%A %a %n' script.sh

Для безпосереднього запуску створеного скрипту необхідні права читання та виконання. У першому рядку зазначено шлях до інтерпретатора /bin/bash.

Після додавання права виконання скрипт отримав права 764. При запуску було виведено текст Laboratory work 3 та ім'я користувача andrii.

![script](screenshots/lab3-17-script.png)

Рисунок 19 – створення та запуск командного скрипту

Наприкінці роботи ознайомився з механізмом дискових квот. Квоти дозволяють обмежувати використання дискового простору та кількість файлів для окремих користувачів або груп.

Переглянув інформацію про файлову систему та встановив пакет quota.

df -h

findmnt -no SOURCE,FSTYPE,OPTIONS /

cat /etc/fstab

sudo apt install quota -y

Основний розділ /dev/sda2 використовує файлову систему ext4. Загальний обсяг розділу становить 40 ГБ, з яких використано 11 ГБ (29%).

![quota install](screenshots/lab3-18-quota-install.png)

Рисунок 20 – інформація про файлову систему та встановлення quota

Перевірив стан квот за допомогою команд:

quota -v

sudo quotaon -p -a

sudo repquota -a

Для роботи з квотами використовуються команди quota, quotacheck, quotaon, quotaoff, edquota та repquota. Вони дозволяють переглядати, перевіряти, вмикати, вимикати та редагувати квоти, а також формувати звіти.

Soft limit – м'яке обмеження, яке дозволяється тимчасово перевищувати.

Hard limit – жорстке обмеження, яке не можна перевищити.

Grace period – період, протягом якого допускається перевищення м'якого обмеження.

Параметри монтування файлових систем зазначаються у файлі /etc/fstab. При традиційному механізмі квот для зберігання інформації можуть використовуватися файли aquota.user та aquota.group.

Після виконання команд активних квот не виявлено. Налаштування файлової системи залишив без змін.

![quota check](screenshots/lab3-18-quota-check.png)

Рисунок 21 – перевірка стану дискових квот

## Висновок

Під час виконання лабораторної роботи навчився створювати, змінювати та видаляти користувачів у Linux, працювати з групами, паролями та правами доступу. На практиці перевірив роботу umask, спеціальних атрибутів файлів та ознайомився з механізмом дискових квот.
