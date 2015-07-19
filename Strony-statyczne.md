Aplikacja została wyposażona w moduł stron statycznych. Moduł wykorzystuje ```sp1ky/django-flatpages-tinymce```, który opiera się na ```django.contrib.flatpages``` i ```django-tinymce```.

# Kontrola uprawnień

Moduł obsługuje podstawową kontrolę uprawnień. W zakresie wyświetlania możliwe jest ograniczenie dostępu do zarejestrowanych użytkowników. 
Natomiast kontrola edycji polega na:
* kontroli dostępu do panelu administracyjnego - wszyscy członkowie zespołu mają do niego dostęp,
* kontroli uprawnienia (prawa) do edycji stron statycznych.

## Nadawanie uprawnienia do edycji

Aby nadawać uprawnienie dla uprawniony członek zespołu w panelu administracyjnym:

1. wybiera  Start › Users › Użytkownicy / użytkowniczki › zmień
1. wyszukuje użytkownika i przechodzi do karty jego edycji,
1. w sekcji "Uprawnienia użytkownika:" spośród "Dostępne uprawnienia użytkownika" odszukuje 
  * "flatpages | strona statyczna | Can delete flat page"
  * "flatpages | strona statyczna | Can change flat page"
  * "flatpages | strona statyczna | Can add flat page"
1. Wyżej wskazane uprawnienia przenosi do "Wybrano uprawnienia użytkownika".
1. Wybiera zapisz.

# Dodanie nowej strony statycznej

Aby dodać nową stronę statyczną uprawniony członek zespołu w panelu administracyjnym:

1. wybiera Start › Strony statyczne › Strony statyczne › Dodaj,
1. określa adres publikacji w zakresie ```http://poradnia.siecobywatelska.pl/pages/{{dane}}```,
1. wypełnia wskazany formularz,
1. upewnia się co do zaznaczenia poprawnej strony publikacji,
1. w sekcji zaawansowanej można:
 * umożliwić dostęp tylko dla zalogowanych użytkowników,
 * wybrać odmienny szablon (obecnie nie funkcjonalnie),
 * uruchomić komentarze (nie wspierane).
1. zapisuje zmienione dane.

# Edycja strony statycznej

Każdy z uprawnieniami do edycji stron statycznych - niezależnie od ewentualnego statusu członka w zespole - z uprawnieniami do edycji stron statycznych ma możliwość edycji treści stron statycznych z pozycji widoku strony.  

Aby dokonać edycji treści strony statycznej należy:

1. przejść do obranej strony statycznej,
1. wybranie przycisku "edit", 
1. wprowadzenie stosownych zmian,
1. zapisanie zmian poprzez wybranie przycisku "save".

Edycja tytułu strony statycznej lub jakiegokolwiek elementu odbywa się wyłącznie z pozycji karty strony statycznej w panelu administracyjnym.

1. wybiera Start › Strony statyczne › Strony statyczne › Dodaj,
1. wyszukuje stronę statyczną i przechodzi do karty jej edycji,
1. dokonuje zmian karty organizacji z poziomu, w szczególności pola tytułu,
1. zapisuje zmienione dane na stronie 

Nie istnieje ogólnodostępny wykaz stron statycznych. Treści do których nie umieszczono linku na stronie pozostają "w głębokim ukryciu" i nie są umieszczone w żadnym ogólnodostępnym wykazie. 