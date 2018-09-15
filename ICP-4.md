## Android Translator
**[Bonus-Questions](#Bonus-Questions)<br>**
### Introduction
Created a android application to translate given word from any language to any language.
### Objectives
* To make login activity with our name and password. 
* Create a translate activity so that the user will be able to select any two of the available languages (one as his source and the other as his target) using [Yandex Translate](https://translate.yandex.com/developers).
* To create a logout button in translate page to direct activity to login page.
### Design and Implementation
* Created source access keys Yandex Translate.
* Designed a login page to get user name and password from the user.
* Redirected the page to translate page when credentials are correct.
* Designed a translate page to get input language name, target language name and text to be converted. Using [Yandex Translate](https://translate.yandex.com/developers) the translated text is shown to the user.
* In addition, added logout functionality to direct translate page to login page 
### Screenshots
#### Login Page
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-4/documentation/login_page.PNG)
#### Example 1
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-4/documentation/input_example_1.PNG)
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-4/documentation/output_example_1.PNG)
#### Example 2
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-4/documentation/input_example_2.PNG)
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-4/documentation/output_example_2.PNG)
#### Example 3
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-4/documentation/input_example_3.PNG)
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-4/documentation/output_example_3.PNG)
### Video
Link to code execution - [here](https://youtu.be/2v0PZV3QzTM)
### Code Snapshots
#### LoginActivity.js
```
public class LoginActivity extends AppCompatActivity {

    EditText var_username;
    EditText var_password;
    Button var_log_in;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.login_activity);

        var_username = (EditText) findViewById(R.id.username);
        var_password = (EditText) findViewById(R.id.password);
        var_log_in = (Button) findViewById(R.id.log_in);

        var_log_in.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                String username_value = var_username.getText().toString().trim();
                String password_value = var_password.getText().toString().trim();
                if(username_value.isEmpty()){
                    Toast.makeText(LoginActivity.this,"Please Enter Username", Toast.LENGTH_SHORT).show();
                }
                if(password_value.isEmpty()){
                    Toast.makeText(LoginActivity.this,"Please Enter Password", Toast.LENGTH_SHORT).show();
                }
                if (username_value.equals("kavin") && password_value.equals("kumar")) {
                    Toast.makeText(LoginActivity.this, "Login Successful", Toast.LENGTH_SHORT).show();
                    Intent launchactivity = new Intent(LoginActivity.this, TranslateActivity.class);
                    startActivity(launchactivity);
                } else {
                    Toast.makeText(LoginActivity.this, "Invalid Username/Password", Toast.LENGTH_SHORT).show();
                }
            }
        });
    }
}
```
#### TranslateActivity.js
```
public class TranslateActivity extends AppCompatActivity {

    String[] languages = {"Azerbaijan", "Albanian", "Amharic", "English", "Arabic", "Armenian",
            "Afrikaans", "Basque", "Mongolian", "Bashkir", "German", "Tamil"};
    String API_URL_first = "https://translate.yandex.net/api/v1.5/tr.json/translate?key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e.c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=";
    String API_URL_second = "&lang=";
    String API_URL_third = "&[format=plain]&[options=1]&[callback=set]";
    AutoCompleteTextView text;
    EditText var_input_language;
    EditText var_target_language;
    EditText var_source_text;
    EditText translated_text;
    Button var_translate;
    Button var_log_out;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.translate_activity);

        var_input_language = (EditText) findViewById(R.id.input_language);
        var_target_language = (EditText) findViewById(R.id.target_language);
        var_source_text = (EditText) findViewById(R.id.source_text);
        translated_text = (EditText) findViewById(R.id.translated_text);
        var_translate = (Button) findViewById(R.id.translate_button);
        var_log_out = (Button) findViewById(R.id.log_out);

        var_translate.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                String translation_option = meMap.get(var_input_language.getText().toString().trim()) + "-" + meMap.get(var_target_language.getText().toString().trim());
                final OkHttpClient client = new OkHttpClient();
                final String url = API_URL_first + var_source_text.getText().toString().trim() + API_URL_second + translation_option + API_URL_third;

                try {
                    Request request = new Request.Builder()
                            .url(url)
                            .build();
                    System.out.println("**********" + url);
                    client.newCall(request).enqueue(new Callback() {
                        @Override
                        public void onFailure(Call call, IOException e) {
                            System.out.println(e.getMessage());
                        }

                        @Override
                        public void onResponse(Call call, Response response) throws IOException {
                            final JSONObject jsonResult;
                            final String result = response.body().string();
                            System.out.println("**********" + result);
                            try {
                                jsonResult = new JSONObject(result);
                                JSONArray convertedTextArray = jsonResult.getJSONArray("text");
                                final String convertedText = convertedTextArray.get(0).toString();
                                Log.d("okHttp", jsonResult.toString());
                                runOnUiThread(new Runnable() {
                                    @Override
                                    public void run() {
                                        translated_text.setText(convertedText);
                                    }
                                });
                            } catch (JSONException e) {
                                e.printStackTrace();
                            }
                        }
                    });
                } catch (Exception ex) {
                    translated_text.setText(ex.getMessage());

                }
            }
        });

        var_log_out.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent launchactivity = new Intent(TranslateActivity.this, LoginActivity.class);
                startActivity(launchactivity);
            }

        });
    }
}
```
#### AndroidManifest.xml
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.kavinkumar.icp_4">
    <uses-permission android:name="android.permission.INTERNET"/>
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="icp 4"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity
            android:name=".LoginActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity android:name=".TranslateActivity"/>
    </application>

</manifest>
```
### Conclusion
Thus created a android application to translate text from given language to target language.
<a name="Bonus-Questions"/>
## Bonus-Questions
#### 1. Differentiate –Linear, Framed, Relative & Constrained layouts
LinearLayout means you can align views one by one (vertically/ horizontally).
RelativeLayout means based on relation of views from its parents and other views.
ConstraintLayout is similar to a RelativeLayout in that it uses relations to position and size widgets, but has additional flexibility and is easier to use in the Layout Editor.
WebView to load html, static or dynamic pages.
FrameLayout to load child one above another, like cards inside a frame, we can place one above another or anywhere inside the frame.
#### 2. Differentiate –implicit and explicit intent
Implicit intent we create inside activity 
Explicit intent we create a call for which activity class to use
#### 3. Do the android apps have main() 
Android apps don't have a single entry point (there's no main() function).
Any android app that starts a activity runs inside its limits, not in app's process.