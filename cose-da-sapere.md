### Setup Firebase

```bash
1. Installa firebase (node.js)
   npm install -g firebase-tools
2. Effettua il login
   firebase login
3. Installa flutterFire CLI
   dart pub global activate flutterfire_cli
4. Esegui
   flutterfire configure

Pacchetti necessari:
- flutter pub add firebase_auth
- flutter pub add firebase_core
- flutter pub add google_sign_in


Flutter Web per firebase:
1. Configura web da firebase
2. Aggiungi al main
   import 'firebase_options.dart';
   await Firebase.initializeApp(  
	options: DefaultFirebaseOptions.currentPlatform,  
	);


Google auth
1. Ottenere lo sha 1:
   & "C:\Program Files\Android\Android Studio\jbr\bin\keytool.exe" -list -v -keystore "$env:USERPROFILE\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android
   Copi quello dove con scritto sha 1

Per DB
1. Aggiungi la libreria
   flutter pub add cloud_firestore
```

## File .env

```shell
1. Installa il pacchetto
   flutter pub add flutter_dotenv

2. Crea il file `.env` e nascondilo
Crea un nuovo file chiamato esattamente `.env` nella root del tuo progetto (stesso livello di `pubspec.yaml` e `lib/`). All interno, inserisci la tua chiave:

TMDB_API_KEY=a76eb5433e8b2f6f9d1f15dfa7acbe02

3. Apri il file `.gitignore` del tuo progetto e assicurati di aggiungere la seguente riga alla fine, in modo che Git ignori il file e non lo carichi su GitHub:

# Ambienti
.env
*.env

3. Dichiara lasset nel pubspec.yaml

flutter:
  uses-material-design: true
  assets:
    - .env                 # Aggiungi questa riga

4. Inizializza DotEnv nel `main.dart`
```
```dart
import 'package:flutter_dotenv/flutter_dotenv.dart'; // Aggiungi import
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // Carica le variabili d'ambiente
  await dotenv.load(fileName: ".env");
  
  // ... (Firebase, Hive, ecc)
  runApp(const ProviderScope(child: MyWatchlistApp()));
}
```
```

5. Utilizza la variabile in api_constants.dart
```
```dart
import 'package:flutter_dotenv/flutter_dotenv.dart'; // Aggiungi import
class ApiConstants {
  ApiConstants._();
  
  static String get tmdbReadAccessToken => dotenv.env['TMDB_API_KEY'] ?? '';
}
```

## Build APK

```
flutter build apk --split-per-abi
```
