name: Build Jarvis
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Create project
        run: |
          mkdir -p app/src/main/java/com/my/jarvis
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF
          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
            namespace 'com.my.jarvis'
            compileSdk 34
            defaultConfig { applicationId 'com.my.jarvis'; minSdk 26; targetSdk 34; versionCode 4; versionName '4.0' }
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.INTERNET"/>
            <uses-permission android:name="android.permission.RECORD_AUDIO"/>
            <queries>
              <intent><action android:name="android.speech.RecognitionService"/></intent>
              <package android:name="com.google.android.youtube"/>
              <package android:name="com.whatsapp"/>
              <package android:name="com.instagram.android"/>
              <intent><action android:name="android.speech.action.RECOGNIZE_SPEECH"/></intent>
              <intent><action android:name="android.intent.action.TTS_SERVICE"/></intent>
            </queries>
            <application android:label="Jarvis" android:theme="@android:style/Theme.Material.NoActionBar">
              <activity android:name=".MainActivity" android:exported="true" android:windowSoftInputMode="adjustResize">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          EOF
          cat > app/src/main/java/com/my/jarvis/MainActivity.java <<'EOF'
          package com.my.jarvis;

          import android.app.Activity;
          import android.content.*;
          import android.app.AlertDialog;
          import android.graphics.*;
          import android.view.View;
          import android.hardware.camera2.CameraManager;
          import android.os.Bundle;
          import android.speech.RecognizerIntent;
          import android.speech.RecognitionListener;
          import android.speech.SpeechRecognizer;
          import android.view.MotionEvent;
          import android.speech.tts.TextToSpeech;
          import android.text.InputType;
          import android.widget.*;
          import java.net.*;
          import java.util.*;
          import org.json.*;

          public class MainActivity extends Activity {
            TextToSpeech tts;
            TextView out;
            EditText msg;
            View glow;
            SpeechRecognizer ear;
            boolean listening, hideOrb;
            ScrollView scroll;
            Button voice, send;
            boolean speak = true;
            JSONArray history = new JSONArray();

            protected void onCreate(Bundle b) {
              super.onCreate(b);
              speak = getPreferences(0).getBoolean("speak", true);
              LinearLayout l = new LinearLayout(this);
              l.setOrientation(LinearLayout.VERTICAL);
              l.setPadding(30, 80, 30, 30);

              Button settings = new Button(this);
            settings.setText("⚙ Settings");
            settings.setOnClickListener(v -> openSettings());
            voice = new Button(this);
              voice.setOnClickListener(v -> setSpeak(!speak));

              out = new TextView(this);
              out.setTextSize(18);
              out.setTextIsSelectable(true);
              scroll = new ScrollView(this);
              scroll.addView(out);

              msg = new EditText(this);
              msg.setHint("Yahan likhiye...");
              send = new Button(this);
              send.setText("Bhejo");
              send.setOnClickListener(v -> {
                String q = msg.getText().toString().trim();
                if (q.isEmpty()) return;
                msg.setText("");
                handle(q);
              });

              Button mic = new Button(this);
              mic.setText("🎤 Boliye");
                mic.setOnClickListener(v -> {
                if (checkSelfPermission("android.permission.RECORD_AUDIO") != 0)
                  requestPermissions(new String[]{"android.permission.RECORD_AUDIO"}, 2);
                else listen();
              });

            LinearLayout row = new LinearLayout(this);
              row.addView(msg, new LinearLayout.LayoutParams(0, -2, 1));
              row.addView(send);

              l.addView(settings);
              l.addView(voice);
              l.addView(scroll, new LinearLayout.LayoutParams(-1, 0, 1));
              l.addView(row);
              l.addView(mic);
              FrameLayout root = new FrameLayout(this);
            root.setBackgroundColor(Color.BLACK);
            root.addView(l);
            glow = new Glow(this);
            root.addView(glow);
            root.addView(new Orb(this));
            setContentView(root);
            applyGlow();
              setLabel();
              tts = new TextToSpeech(this, st -> { if (st == 0) tts.setLanguage(new Locale("hi", "IN")); });
            }

            protected void onDestroy() {
              tts.shutdown();
            if (ear != null) ear.destroy();
              super.onDestroy();
            }

            public void onRequestPermissionsResult(int req, String[] perms, int[] res) {
              if (req != 2) return;
              if (res.length > 0 && res[0] == 0) listen();
              else reply("Mic ki permission chahiye");
            }

            void listen() {
              if (!send.isEnabled()) return;
              if (!SpeechRecognizer.isRecognitionAvailable(this)) { reply("Google voice typing nahi mila"); return; }
              tts.stop();
              if (ear != null) ear.destroy();
              ear = SpeechRecognizer.createSpeechRecognizer(this);
              ear.setRecognitionListener(new RecognitionListener() {
                public void onResults(Bundle r) {
                  listening = false;
                  ArrayList<String> words = r.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION);
                  if (words != null && !words.isEmpty()) handle(words.get(0));
                }
                public void onError(int e) { listening = false; show("Jarvis: Sunai nahi diya, dobara boliye"); }
                public void onReadyForSpeech(Bundle b) {}
                public void onBeginningOfSpeech() {}
                public void onRmsChanged(float r) {}
                public void onBufferReceived(byte[] b) {}
                public void onEndOfSpeech() {}
                public void onPartialResults(Bundle b) {}
                public void onEvent(int t, Bundle b) {}
              });
              Intent i = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
              i.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
              i.putExtra(RecognizerIntent.EXTRA_LANGUAGE, "hi-IN");
              listening = true;
              hideOrb = false;
              ear.startListening(i);
            }

            class Orb extends View {
              Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);
              final int[] colors = {0x00CFFF, 0xFF3030, 0x30FF70, 0xFFC030};

              Orb(Context c) { super(c); }

              boolean active() {
                return !hideOrb && (listening || !send.isEnabled() || (tts != null && tts.isSpeaking()));
              }

              public boolean onTouchEvent(MotionEvent e) {
                if (!active()) return false;
                hideOrb = true;
                listening = false;
                if (ear != null) ear.cancel();
                tts.stop();
                return true;
              }

              protected void onDraw(Canvas canvas) {
                postInvalidateDelayed(40);
                if (!active()) return;
                float x = getWidth() / 2f, y = getHeight() / 2f, size = getWidth() * 0.22f;
                int color = 0xFF000000 | colors[getPreferences(0).getInt("color", 0)];
                double t = System.currentTimeMillis() / 180.0;
                canvas.drawColor(0xE6000000);
                float core = size * (float) (0.75 + 0.08 * Math.sin(t));
                paint.setStyle(Paint.Style.FILL);
                paint.setShader(new RadialGradient(x, y, core, new int[]{0xFFFFFFFF, color, color & 0x00FFFFFF},
                  new float[]{0f, 0.4f, 1f}, Shader.TileMode.CLAMP));
                canvas.drawCircle(x, y, core, paint);
                paint.setShader(null);
                paint.setColor(color);
                paint.setStyle(Paint.Style.STROKE);
                paint.setStrokeCap(Paint.Cap.ROUND);
                paint.setStrokeWidth(9);
                for (int n = 0; n < 60; n++) {
                  double a = n * Math.PI / 30;
                  float len = size * (float) (0.12 + 0.35 * Math.abs(Math.sin(t + n * 0.7) * Math.sin(t * 0.4 + n * 0.23)));
                  canvas.drawLine(x + (float) Math.cos(a) * size, y + (float) Math.sin(a) * size,
                    x + (float) Math.cos(a) * (size + len), y + (float) Math.sin(a) * (size + len), paint);
                }
                paint.setStyle(Paint.Style.FILL);
                paint.setTextSize(48);
                paint.setTextAlign(Paint.Align.CENTER);
                String state = listening ? "Sun raha hoon..." : !send.isEnabled() ? "Soch raha hoon..." : "Bol raha hoon...";
                canvas.drawText(state, x, y + size * 2.1f, paint);
              }
            }

            void handle(String q) {
              if (!send.isEnabled()) return;
              hideOrb = false;
              if (ear != null) ear.cancel();
              listening = false;
                show("Aap: " + q);
              String t = q.toLowerCase().trim();
              boolean open = has(t, "kholo", "खोलो", "open", "ओपन", "chalao", "चलाओ");
              if (is(t, "chup", "chup ho jao", "awaaz band", "चुप", "चुप हो जाओ", "आवाज बंद", "आवाज़ बंद")) {
                setSpeak(false); reply("Theek hai, ab sirf likhunga");
              } else if (is(t, "bolo", "awaaz on", "awaaz chalu", "बोलो", "आवाज चालू", "आवाज़ चालू")) {
                setSpeak(true); reply("Awaaz chalu hai");
              }
              else if (has(t, "torch", "टॉर्च")) torch(!has(t, "off", "band", "बंद", "ऑफ"));
              else if (open && has(t, "youtube", "यूट्यूब")) app("com.google.android.youtube");
              else if (open && has(t, "whatsapp", "व्हाट्सएप", "व्हाट्सऐप", "वॉट्सऐप")) app("com.whatsapp");
              else if (open && has(t, "instagram", "इंस्टाग्राम")) app("com.instagram.android");
              else ask(q);
            }

            boolean has(String t, String... words) {
              for (String w : words) if (t.contains(w)) return true;
              return false;
            }

            boolean is(String t, String... words) {
              for (String w : words) if (t.equals(w)) return true;
              return false;
            }

            void setSpeak(boolean on) {
              speak = on;
              getPreferences(0).edit().putBoolean("speak", on).apply();
              if (!on && tts != null) tts.stop();
              setLabel();
            }

            void applyGlow() {
              glow.setVisibility(getPreferences(0).getBoolean("glow", true) ? View.VISIBLE : View.GONE);
              glow.invalidate();
            }

            void openSettings() {
              SharedPreferences p = getPreferences(0);
              LinearLayout box = new LinearLayout(this);
              box.setOrientation(LinearLayout.VERTICAL);
              box.setPadding(40, 20, 40, 20);
              EditText k = new EditText(this);
              k.setHint("Gemini API key");
              k.setInputType(InputType.TYPE_CLASS_TEXT | InputType.TYPE_TEXT_VARIATION_PASSWORD);
              k.setText(p.getString("key", ""));
              CheckBox v = new CheckBox(this);
              v.setText("Awaaz");
              v.setChecked(speak);
              CheckBox g = new CheckBox(this);
              g.setText("Chaaron taraf light");
              g.setChecked(p.getBoolean("glow", true));
              RadioGroup colors = new RadioGroup(this);
              String[] names = {"Neeli", "Laal", "Hari", "Sunehri"};
              for (int n = 0; n < names.length; n++) {
                RadioButton r = new RadioButton(this);
                r.setText(names[n]);
                r.setId(n + 1);
                colors.addView(r);
              }
              colors.check(p.getInt("color", 0) + 1);
              box.addView(k);
              box.addView(v);
              box.addView(g);
              box.addView(colors);
              ScrollView sv = new ScrollView(this);
              sv.addView(box);
              new AlertDialog.Builder(this).setTitle("Settings").setView(sv)
                .setPositiveButton("Save", (d, w) -> {
                  p.edit().putString("key", k.getText().toString().trim())
                    .putBoolean("glow", g.isChecked())
                    .putInt("color", colors.getCheckedRadioButtonId() - 1).apply();
                  setSpeak(v.isChecked());
                  applyGlow();
                })
                .setNegativeButton("Cancel", null).show();
            }

            class Glow extends View {
              Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);
              final int[] colors = {0xFF00CFFF, 0xFFFF3030, 0xFF30FF70, 0xFFFFC030};

              Glow(Context c) {
                super(c);
                paint.setStyle(Paint.Style.STROKE);
                paint.setStrokeWidth(8);
              }

              protected void onDraw(Canvas canvas) {
                boolean busy = !send.isEnabled() || (tts != null && tts.isSpeaking());
                double time = System.currentTimeMillis() / (busy ? 150.0 : 600.0);
                double pulse = 0.65 + 0.35 * Math.sin(time);
                paint.setColor(colors[getPreferences(0).getInt("color", 0)]);
                for (int n = 0; n < 8; n++) {
                  paint.setAlpha((int) (pulse * 220 * (8 - n) / 8));
                  float e = 4 + n * 7;
                  canvas.drawRoundRect(e, e, getWidth() - e, getHeight() - e, 40, 40, paint);
                }
                postInvalidateDelayed(40);
              }
            }

            void setLabel() {
              voice.setText(speak ? "🔊 Awaaz: ON" : "🔇 Awaaz: OFF");
            }

            void show(String text) {
              out.append(text + "\n\n");
              scroll.post(() -> scroll.fullScroll(ScrollView.FOCUS_DOWN));
            }

            void reply(String text) {
              show("Jarvis: " + text);
              if (speak) tts.speak(text, TextToSpeech.QUEUE_FLUSH, null, "j");
            }

            void torch(boolean on) {
              try {
                CameraManager c = (CameraManager) getSystemService(CAMERA_SERVICE);
                c.setTorchMode(c.getCameraIdList()[0], on);
                reply(on ? "Torch on kar di" : "Torch band kar di");
              } catch (Exception e) { reply("Torch nahi chal payi"); }
            }

            void app(String pkg) {
              Intent i = getPackageManager().getLaunchIntentForPackage(pkg);
              if (i == null) reply("Yeh app phone mein nahi hai");
              else { reply("Khol raha hoon"); startActivity(i); }
            }

            void ask(String q) {
              String k = getPreferences(0).getString("key", "");
              if (k.isEmpty()) { reply("Settings mein API key daaliye"); return; }
              String body;
              try {
                history.put(part(q).put("role", "user"));
                while (history.length() > 19) { history.remove(0); history.remove(0); }
                body = new JSONObject()
                  .put("systemInstruction", part("Tum Jarvis ho. User jis bhasha mein likhe (Hindi ya Hinglish), usi mein chhota, saaf jawab do. Markdown mat use karo."))
                  .put("contents", history).toString();
              } catch (JSONException e) { reply("Sawaal bhej nahi paya"); return; }
              send.setEnabled(false);
              new Thread(() -> {
                String answer;
                boolean ok = false;
                try {
                  HttpURLConnection c = (HttpURLConnection) new URL("https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent").openConnection();
                  c.setRequestProperty("x-goog-api-key", k);
                  c.setRequestProperty("Content-Type", "application/json");
                  c.setConnectTimeout(15000);
                  c.setReadTimeout(60000);
                  c.setDoOutput(true);
                  c.getOutputStream().write(body.getBytes("UTF-8"));
                  if (c.getResponseCode() != 200) answer = "Error " + c.getResponseCode() + ". Key ya limit check karein.";
                  else {
                    Scanner sc = new Scanner(c.getInputStream(), "UTF-8").useDelimiter("\\A");
                    JSONArray p = new JSONObject(sc.next()).getJSONArray("candidates").getJSONObject(0).getJSONObject("content").getJSONArray("parts");
                    answer = p.getJSONObject(0).getString("text");
                    ok = true;
                  }
                } catch (Exception e) { answer = "Jawab nahi mil paya. Internet check karein."; }
                String a = answer;
                boolean good = ok;
                runOnUiThread(() -> {
                  try {
                    if (good) history.put(part(a).put("role", "model"));
                    else history.remove(history.length() - 1);
                  } catch (JSONException e) { history = new JSONArray(); }
                  send.setEnabled(true);
                  reply(a);
                });
              }).start();
            }

            JSONObject part(String text) throws JSONException {
              return new JSONObject().put("parts", new JSONArray().put(new JSONObject().put("text", text)));
            }
          }
          EOF
      - name: Build APK
        run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: Jarvis
          path: app/build/outputs/apk/debug/app-debug.apk
          
