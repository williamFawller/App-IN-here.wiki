# Welcome to the App-IN-here wiki!



public class MainActivity extends AppCompatActivity {


    private static final int REQUEST_PERMISSION_CODE = 1;
    String[] fromLanguages = {"From", "English", "Hindi", "Arabic", "Belarusian", "German", "Russian", "Polish", "Chinese", "French", "Italian", "Korean", "Polish", "Vietnamese", "Turkish", "Spanish"};

    String[] toLanguages = {"To", "English", "Hindi", "Arabic", "Belarusian", "German", "Russian", "Polish", "Chinese", "French", "Italian", "Korean", "Polish", "Vietnamese", "Turkish", "Spanish",};

    int languageCode, fromLanguageCode, tolanguageCode = 0;

    private Spinner fromSpinner, toSpinner;
    private TextInputEditText sourceEdt;
    private ImageView micIV;
    private MaterialButton translateBtn;
    private TextView translatedTV;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        fromSpinner = findViewById(R.id.idFromSpinner);
        toSpinner = findViewById(R.id.idToSpinner);
        sourceEdt = findViewById(R.id.idEdtSource);
        micIV = findViewById(R.id.idIVMic);
        translateBtn = findViewById(R.id.idBtnTranslate);
        translatedTV = findViewById(R.id.idTVTranslatedTV);

        fromSpinner.setOnItemSelectedListener(new AdapterView.OnItemSelectedListener() {
            @Override
            public void onItemSelected(AdapterView<?> parent, View view, int position, long id) {
                fromLanguageCode = getFLanguageCode(fromLanguages[position]);
            }

            @Override
            public void onNothingSelected(AdapterView<?> parent) {

            }
        });
        ArrayAdapter fromAdapter = new ArrayAdapter(this, R.layout.spinner_item, fromLanguages);
        fromAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        fromSpinner.setAdapter(fromAdapter);

        toSpinner.setOnItemSelectedListener(new AdapterView.OnItemSelectedListener() {
            @Override
            public void onItemSelected(AdapterView<?> parent, View view, int position, long id) {
                tolanguageCode = getFromLanguageCode(toLanguages[position]);
            }

            @Override
            public void onNothingSelected(AdapterView<?> parent) {

            }
        });
        ArrayAdapter toAdapter = new ArrayAdapter(this, R.layout.spinner_item, toLanguages);
        toAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        toSpinner.setAdapter(toAdapter);

        translateBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                translatedTV.setText("");
                if (sourceEdt.getText().toString().isEmpty()) {
                    Toast.makeText(MainActivity.this, "Please Enter Text To Translate", Toast.LENGTH_SHORT).show();
                } else if (fromLanguageCode == 0) {
                    Toast.makeText(MainActivity.this, "Please Select source Language", Toast.LENGTH_SHORT).show();
                } else if (tolanguageCode == 0) {
                    Toast.makeText(MainActivity.this, "Please Select The Language To Make Translation", Toast.LENGTH_SHORT).show();
                } else {
                    translateText(fromLanguageCode, tolanguageCode, sourceEdt.getText().toString());
                }
            }
        });

        micIV.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent i = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
                i.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
                i.putExtra(RecognizerIntent.EXTRA_LANGUAGE, Locale.getDefault());
                i.putExtra(RecognizerIntent.EXTRA_PROMPT, "Speak To Convert Into Text");
                try {
                    startActivityForResult(i, REQUEST_PERMISSION_CODE);
                } catch (Exception e) {
                    e.printStackTrace();
                    Toast.makeText(MainActivity.this, "" + e.getMessage(), Toast.LENGTH_SHORT).show();
                }
            }
        });
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == REQUEST_PERMISSION_CODE) {
            if (resultCode == RESULT_OK && data != null) {
                ArrayList<String> result = data.getStringArrayListExtra(RecognizerIntent.EXTRA_RESULTS);
                sourceEdt.setText(result.get(0));
            }
        }
    }

    private void translateText(int fromLanguageCode, int tolanguageCode, String source) {
        translatedTV.setText("Downloading Model..");
        FirebaseTranslatorOptions options = new FirebaseTranslatorOptions.Builder()
                .setSourceLanguage(fromLanguageCode)
                .setSourceLanguage(tolanguageCode)
                .build();
        FirebaseTranslator translator = FirebaseNaturalLanguage.getInstance().getTranslator(options);
        FirebaseModelDownloadConditions conditions = new FirebaseModelDownloadConditions.Builder().build();

        translator.downloadModelIfNeeded(conditions).addOnSuccessListener(new OnSuccessListener<Void>() {
            @Override
            public void onSucess(Void unused) {
                translatedTV.setText("Translating..");
                translator.translate(source).addOnSuccessListener(new OnSuccessListener<String>() {

                    @Override
                    public void onSuccess(String s) {
                        translatedTV.setText(s);

                    }
                }).addOnFailureListener(new OnFailureListener() {
                    @Override
                    public void onFailure(@NonNull Exception e) {
                        Toast.makeText(MainActivity.this, "Fail To Translate:" + e.getMessage(), Toast.LENGTH_SHORT).show();
                    }
                });
            }

        }).addOnFailureListener(new OnFailureListener() {
            @Override
            public void onFailure(@NonNull Exception e) {
                Toast.makeText(MainActivity.this,"Fail To Download Model",Toast.LENGTH_SHORT).show();
            }
        });

    }




        public int getFromLanguageCode(String language) {
                int languageCode = 0;
                switch (language) {
                    case "English":
                        languageCode = FirebaseTranslateLanguage.EN;
                        break;
                    case "Hindi":
                        languageCode = FirebaseTranslateLanguage.HI;
                        break;
                    case "Arabic":
                        languageCode = FirebaseTranslateLanguage.AR;
                        break;
                    case "Belarusian":
                        languageCode = FirebaseTranslateLanguage.BE;
                        break;
                    case "German":
                        languageCode = FirebaseTranslateLanguage.DE;
                        break;
                    case "Russian":
                        languageCode = FirebaseTranslateLanguage.RU;
                        break;
                    case "Polish":
                        languageCode = FirebaseTranslateLanguage.PL;
                        break;
                    case "Chinese":
                        languageCode = FirebaseTranslateLanguage.ZH;
                        break;
                    case "French":
                        languageCode = FirebaseTranslateLanguage.FR;
                        break;
                    case "Irish":
                        languageCode = FirebaseTranslateLanguage.IS;
                        break;
                    case "Italian":
                        languageCode = FirebaseTranslateLanguage.IT;
                        break;
                    case "Korean":
                        languageCode = FirebaseTranslateLanguage.KO;
                        break;
                    case "Vietnamese":
                        languageCode = FirebaseTranslateLanguage.VI;
                        break;
                    case "Turkish":
                        languageCode = FirebaseTranslateLanguage.TR;
                        break;
                    case "Spanish":
                        languageCode = FirebaseTranslateLanguage.ES;
                        break;
                    default:
                        languageCode = 0;
                }

                return languageCode;
            }
        }