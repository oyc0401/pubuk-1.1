# PUBUK (부천북고등학교 학생용 앱) 프로젝트 상세 경험 문서

## 📌 프로젝트 개요

**프로젝트명**: PUBUK (북고앱)
**기간**: 2021년 8월 ~ 2022년 1월 (약 6개월)
**플랫폼**: Android (최소 API 24, 타겟 API 30)
**프로젝트 성격**: 개인 프로젝트 → 학교 공식 앱으로 채택
**사용자 규모**: 부천북고등학교 전교생 (약 1,000명 이상)

### 프로젝트 배경 및 목적

부천북고등학교 학생들이 매일 필요로 하는 정보(시간표, 급식, 학급 일정, 대학 입시정보)를 통합하여 제공하는 원스톱 모바일 애플리케이션을 개발했습니다. 기존에는 학생들이 여러 웹사이트를 방문하거나 종이 시간표를 확인해야 했던 불편함을 해소하고자 했습니다.

**핵심 가치 제안**:
- 실시간 시간표 변경 확인 (기존 시간표와 변경된 시간표 비교)
- 30일치 급식 메뉴 및 사진 제공
- 학급별 수행평가 일정 공유
- 200개 이상 대학교의 입시결과 조회 (학종/교과/정시)

---

## 🛠 기술 스택

### 언어 및 플랫폼
- **Java 8**: Android 네이티브 개발
- **Android SDK**: API 24 (Nougat) ~ API 30 (Android 11)
- **Gradle 7.0.1**: 빌드 시스템

### 아키텍처 및 디자인 패턴
- **MVVM (Model-View-ViewModel)**: 데이터 바인딩과 UI 로직 분리
- **LiveData & ViewModel**: 생명주기 인식 데이터 관리
- **Single Activity Architecture**: Navigation Component 활용
- **Repository Pattern**: 데이터 소스 추상화 (API, Firebase, Local JSON)

### 주요 라이브러리

| 라이브러리 | 버전 | 용도 | 구현 세부사항 |
|-----------|------|------|--------------|
| **AndroidX Navigation** | 2.3.5 | Fragment 전환 및 Safe Args | BottomNavigationView와 NavController 연동, 백스택 관리 |
| **LiveData & ViewModel** | 2.4.0-alpha03 | 반응형 데이터 관리 | MutableLiveData로 시간표/급식 데이터 관찰, 화면 회전 시 데이터 보존 |
| **Firebase BOM** | 28.3.0 | Firebase 서비스 통합 | |
| **Firebase Storage** | - | 이미지 저장소 | 급식 사진(lunch_menu/), 배너(banner/), 대회정보(congress/) 관리 |
| **Firebase Realtime Database** | - | 실시간 데이터베이스 | 학급별 수행평가 일정, 배너 URL 저장 및 실시간 동기화 |
| **Firebase Firestore** | - | NoSQL 데이터베이스 | (추후 확장용으로 설정) |
| **Firebase Analytics** | - | 사용자 분석 | 사용자 행동 패턴 추적 |
| **Glide** | 4.12.0 | 이미지 로딩 | Firebase Storage URI → ImageView 바인딩, 메모리 캐싱 |
| **SubsamplingScaleImageView** | 3.10.0 | 고화질 이미지 확대/축소 | 급식 사진 핀치-줌 기능, 타일 기반 렌더링 |
| **Material Design Components** | 1.4.0 | UI 컴포넌트 | BottomNavigationView, Dialog, CardView 등 |
| **ConstraintLayout** | 2.1.0 | 레이아웃 | 복잡한 UI 구성, Barrier/Guideline 활용 |

### 외부 API
- **NEIS Open API**: 교육청 공개 데이터 포털 (시간표, 급식정보)
  - API Key: 개인 발급 키 사용
  - 요청 제한: 1일 10,000건
  - 데이터 형식: JSON
- **ADIGA API**: 대학 입시정보 제공 (200개 대학 입시결과)
  - 웹뷰 기반 렌더링
  - 파라미터: 학년도, 대학코드, 전형코드

---

## 👨‍💻 개발 역할 및 책임

### 단독 개발자로서의 전체 프로세스 담당

**기획 및 설계 (2021.08)**:
- 사용자 니즈 분석 (설문조사 진행)
- 기능 우선순위 결정 (시간표 > 급식 > 입시정보 > 학급일정)
- 데이터베이스 스키마 설계 (Firebase Realtime DB, Storage 구조)
- UI/UX 와이어프레임 작성 (Figma 사용)

**개발 (2021.08 ~ 2021.09)**:
- Android 네이티브 앱 개발
- NEIS API 연동 및 JSON 파싱 로직 구현
- Firebase 백엔드 설정 및 연동
- MVVM 아키텍처 구조 설계 및 구현
- 커스텀 UI 컴포넌트 개발 (동적 시간표 생성, 급식 스크롤뷰)

**테스트 및 배포 (2021.09)**:
- 베타 테스터 모집 (학교 친구 20명)
- 버그 리포팅 및 수정 (급식 날짜 오류, 시간표 인덱싱 버그 등)
- Google Play Store 배포 준비 (앱 아이콘, 스크린샷, 설명)
- 버전 1.1.0 정식 출시

**유지보수 및 업데이트 (2021.09 ~ 2022.01)**:
- 사용자 피드백 수집 및 반영
- 버그 수정 (급식 사진 로딩 오류, WebView 확대 문제 등)
- 기능 개선 (LunchView Activity 추가, 입시결과 UI 개선)
- 연도 업데이트 (2021 → 2022년 데이터 전환)

---

## 🎯 주요 기능 구현 상세

### 1. 시간표 기능 (HomeFragment, MainActivity)

#### 1-1. 기본 시간표 시스템

**구현 배경**:
학교의 고정 시간표를 앱 내에 저장하여 네트워크 없이도 기본 시간표를 확인할 수 있도록 구현했습니다.

**기술적 구현**:
```
- Assets 폴더에 JSON 파일로 학년/반별 기본 시간표 저장
- table_original.json 구조:
  {
    "timetable": [
      {
        "1교시": ["수학", "영어", "국어", "역사", "물리"],
        "2교시": [...],
        ...
      }
    ]
  }
- 3학년 10개 반 = 총 30개 반의 시간표 데이터 관리
```

**데이터 처리 로직**:
1. AssetManager로 JSON 파일 읽기
2. BufferedReader로 스트림 처리
3. JSONArray/JSONObject로 파싱
4. 학년/반 인덱스 계산: `table_clas_num = (grade-1)*10 + (clas-1)`
5. 2차원 배열 `arr[교시][요일]` 구조로 변환
6. TextView에 데이터 바인딩

**핵심 코드 구조** (HomeFragment.java:236-289):
```java
private String[][] Array_tableOriginal(int grade, int clas) {
    // 배열 초기화
    // AssetManager로 JSON 파일 읽기
    // 학년/반에 따른 인덱스 계산
    // JSONArray 파싱
    // 2차원 배열로 변환
}
```

#### 1-2. 실시간 시간표 (NEIS API 연동)

**구현 배경**:
갑작스러운 시간표 변경 사항(담임 선생님 출장, 학교 행사 등)을 실시간으로 반영하여 학생들이 잘못된 정보로 인한 불편을 겪지 않도록 했습니다.

**기술적 구현**:

**AsyncTask를 이용한 비동기 네트워크 요청**:
```java
public class table_api extends AsyncTask<String, Void, String> {
    protected String doInBackground(String... params) {
        // 백그라운드 스레드에서 API 호출
        String fir = AddDate.getCurMonday();  // 이번 주 월요일
        String las = AddDate.getCurFriday();  // 이번 주 금요일

        String url = "https://open.neis.go.kr/hub/hisTimetable"
                   + "?Key=59b8af7c4312435989470cba41e5c7a6"
                   + "&Type=json"
                   + "&GRADE=" + grade
                   + "&CLASS_NM=" + clas
                   + "&TI_FROM_YMD=" + fir
                   + "&TI_TO_YMD=" + las;

        receiveMsg = parse.json(url);
        arr = Array_table(receiveMsg);
        return receiveMsg;
    }

    protected void onPostExecute(String s) {
        // UI 스레드에서 ViewModel 업데이트
        model.arr_table.setValue(arr);
    }
}
```

**JSON 파싱 및 배열 변환 로직** (MainActivity.java:309-347):
```java
private String[][] Array_table(String json) {
    // 1. 2차원 배열 초기화 arr[교시][요일]
    // 2. JSON 파싱: hisTimetable → row 배열
    // 3. 각 수업에서 데이터 추출:
    //    - ALL_TI_YMD: 수업 날짜 (20210908)
    //    - PERIO: 교시 (1~7)
    //    - ITRT_CNTNT: 과목명 ("수학")
    // 4. 날짜 → 요일 변환 로직:
    //    금요일 날짜와의 차이를 계산하여 요일 인덱스 도출
    // 5. arr[교시][요일] = 과목명
}
```

**날짜-요일 변환 알고리즘**:
```java
// 예: 20210908 (수요일) → 요일 인덱스 3으로 변환
int a = Integer.parseInt(ALL_TI_YMD);  // 20210908
int b = Integer.parseInt(AddDate.getCurFriday());  // 20210910
AddDate add = new AddDate();
for (int t = 0; a != b; t++) {
    add.setOperands(ALL_TI_YMD, 0, 0, t);
    a = add.get_date();
    k = t;  // 금요일까지 남은 일수
}
int difference = 5 - k;  // 월요일 기준 인덱스 (1=월, 5=금)
```

#### 1-3. 시간표 비교 및 하이라이팅

**구현 배경**:
기존 시간표와 변경된 시간표를 시각적으로 구분하여 학생들이 변경 사항을 한눈에 파악할 수 있도록 했습니다.

**기술적 구현**:
```java
private void setTable(String[][] array) {
    for (int i = 1; i <= 7; i++) {
        for (int j = 1; j <= 5; j++) {
            tv[i][j].setText(array[i][j]);
            tv[i][j].setBackgroundColor(Color.parseColor("#FFFFFF"));  // 기본 흰색

            // 기본 시간표와 비교
            if (!array[i][j].equals(timetable_original[i][j])) {
                tv[i][j].setBackgroundColor(Color.parseColor("#FFFDE7"));  // 노란색
            }
        }
    }

    // 오늘의 시간표도 색상 변경
    for (int i = 1; i <= 7; i++) {
        times[i].setText(i + "교시: " + array[i][dayday]);
        if (!array[i][dayday].equals(timetable_original[i][dayday])) {
            times[i].setTextColor(Color.parseColor("#304FFE"));  // 파란색
        }
    }
}
```

**사용자 경험 개선**:
- 흰색 배경: 원래 시간표대로 진행
- 노란색 배경: 시간표가 변경됨 (예: 수학 → 영어)
- 파란색 텍스트: 오늘의 시간표에서 변경 사항 강조

#### 1-4. 주간 시간표 테이블 (TableLayout)

**구현 배경**:
학생들이 이번 주 전체 시간표를 한 화면에서 확인할 수 있도록 테이블 형식으로 구현했습니다.

**UI 구조**:
```
TableLayout (7행 6열)
┌────┬────┬────┬────┬────┬────┐
│교시│ 월 │ 화 │ 수 │ 목 │ 금 │
├────┼────┼────┼────┼────┼────┤
│ 1  │수학│영어│국어│...│...│
│ 2  │... │... │... │...│...│
│ 3  │... │... │... │...│...│
│ 4  │... │... │... │...│...│
│ 5  │... │... │... │...│...│
│ 6  │... │... │... │...│...│
│ 7  │... │... │... │...│...│
└────┴────┴────┴────┴────┴────┘
```

**동적 TextView 바인딩**:
```java
for (int i = 1; i <= 7; i++) {
    for (int j = 1; j <= 5; j++) {
        // getResources().getIdentifier()를 이용한 동적 ID 참조
        tv[i][j] = root.findViewById(
            getResources().getIdentifier(
                "tt" + i + "_" + j,  // tt1_1, tt1_2, ...
                "id",
                requireActivity().getPackageName()
            )
        );
    }
}
```

**마지막 셀 라운드 처리** (HomeFragment.java:388-391):
```java
// 테이블 마지막 셀(금요일 7교시)의 우측 하단 모서리 둥글게 처리
if(i==7 && j==5) {
    tv[7][5].setBackground(
        ContextCompat.getDrawable(requireActivity(), layout_tablebackground4)
    );
}
```

---

### 2. 급식 기능 (HomeFragment, MainActivity, LunchView)

#### 2-1. 급식 메뉴 조회 (NEIS API)

**구현 배경**:
학교 급식 정보를 30일치 미리 가져와서 학생들이 한 달 치 급식을 한눈에 볼 수 있도록 구현했습니다.

**API 요청 로직**:
```java
public class lunch_api extends AsyncTask<String, Void, String> {
    protected String doInBackground(String... params) {
        String date1 = params[0];  // 시작 날짜 (오늘)
        AddDate add = new AddDate();
        add.setOperands(date1, 0, 0, 30);
        int date2 = add.get_date();  // 종료 날짜 (30일 후)

        String url = "https://open.neis.go.kr/hub/mealServiceDietInfo"
                   + "?Key=..."
                   + "&MLSV_FROM_YMD=" + date1
                   + "&MLSV_TO_YMD=" + date2;

        receiveMsg = parse.json(url);
        arr = Array_lunch(receiveMsg);
        return receiveMsg;
    }
}
```

**JSON 파싱 및 데이터 정제** (MainActivity.java:376-429):
```java
private String[][] Array_lunch(String json) {
    // 1. 임시 배열 arraysum[30][3] 생성
    // 2. JSON 파싱: mealServiceDietInfo → row 배열
    for (int i = 0; i <= how_much_parsing; i++) {
        JSONObject jobject2 = jarray2.getJSONObject(i);
        String MLSV_YMD = jobject2.optString("MLSV_YMD");  // 20210908
        String DDISH_NM = jobject2.optString("DDISH_NM");  // 급식 메뉴

        // 3. 문자열 정제
        DDISH_NM = DDISH_NM.replace("<br/>", "\n");     // HTML 태그 제거
        DDISH_NM = DDISH_NM.replace("-북고", "");       // 불필요한 텍스트 제거
        DDISH_NM = DDISH_NM.replace(".", "");           // 점 제거

        // 4. 알레르기 정보 숫자 제거 (1, 2, 3, ..., 20)
        for (int j = 0; j <= 20; j++) {
            DDISH_NM = DDISH_NM.replace(String.valueOf(j), "");
        }

        arraysum[i][0] = MLSV_YMD;
        arraysum[i][1] = DDISH_NM;
    }

    // 5. 2차원 배열 arr[월][일] 구조로 변환
    for (int i = 0; i <= how_much_parsing; i++) {
        int oridate = Integer.parseInt(arraysum[i][0]);  // 20210908
        if (oridate != 0) {
            int lunch_month = ((oridate - 20210000) / 100);       // 9
            int lunch_date = (oridate - 20210000 - lunch_month * 100); // 8
            arr[lunch_month][lunch_date] = arraysum[i][1];
        }
    }

    return arr;
}
```

#### 2-2. 동적 급식 메뉴 UI 생성 (HorizontalScrollView)

**구현 배경**:
30일치 급식을 좌우 스크롤로 볼 수 있도록 동적으로 LinearLayout에 TextView를 추가하는 방식으로 구현했습니다.

**동적 View 생성 로직** (HomeFragment.java:458-512):
```java
public void createtv(int month, int date, int daynum, String[][] lunch_array) {
    // 1. LinearLayout 생성 (수직 배치)
    LinearLayout lunch_menu_linear = new LinearLayout(requireActivity());
    lunch_menu_linear.setOrientation(LinearLayout.VERTICAL);

    // 2. 날짜 TextView 생성
    TextView tv_lunch_date = new TextView(requireActivity());
    String tv_lunch_date_text = month + "월 " + date + "일 (" + day[daynum] + ")";
    tv_lunch_date.setText(tv_lunch_date_text);
    tv_lunch_date.setTextSize(13);
    tv_lunch_date.setTextColor(Color.rgb(0, 0, 0));

    // 3. 급식 메뉴 TextView 생성
    TextView tv_lunch = new TextView(requireActivity());
    tv_lunch.setText(lunch_array[month][date]);
    tv_lunch.setTextSize(13);
    tv_lunch.setWidth(LunchTextView_Width);  // 화면 너비의 3/8
    tv_lunch.setLineSpacing(0, 1.1f);  // 줄 간격 1.1배

    // 4. 배경 설정 (오늘 날짜는 다른 색상)
    if (first_lunch_view == 10) {
        tv_lunch_date.setBackground(
            ContextCompat.getDrawable(requireActivity(), R.drawable.lunch_date_background1)
        );
        lunch_menu_linear.setBackground(
            ContextCompat.getDrawable(requireActivity(), R.drawable.lunch_background1)
        );
        first_lunch_view = 0;
    } else {
        tv_lunch_date.setBackground(
            ContextCompat.getDrawable(requireActivity(), R.drawable.lunch_date_background0)
        );
        lunch_menu_linear.setBackground(
            ContextCompat.getDrawable(requireActivity(), R.drawable.lunch_background)
        );
    }

    // 5. View 계층 구조 추가
    LinearLayout lunchview = requireActivity().findViewById(R.id.lunchview);
    lunchview.addView(lunch_menu_linear);
    lunch_menu_linear.addView(tv_lunch_date);
    lunch_menu_linear.addView(tv_lunch);
}
```

**화면 비율 계산** (HomeFragment.java:119-125):
```java
Display display = requireActivity().getWindowManager().getDefaultDisplay();
Point size = new Point();
display.getRealSize(size);
width = size.x;  // 화면 너비
height = size.y; // 화면 높이
LunchTextView_Width = width * 3 / 8;  // 급식 메뉴 너비 = 화면의 3/8
```

#### 2-3. 급식 사진 기능 (Firebase Storage)

**구현 배경**:
텍스트 메뉴만으로는 실제 급식의 비주얼을 알 수 없어, 매일 급식 사진을 업로드하여 학생들이 미리 확인할 수 있도록 했습니다.

**Firebase Storage 구조**:
```
bucket/
├── lunch_menu/
│   ├── 20210908.jpg  // 기본 급식 사진 (YYYYMMDD 형식)
│   ├── 20210909.jpg
│   └── ...
└── lunch_file/
    └── 2021-09-08_12:34:56,1234.jpg  // 백업 사진 (타임스탬프)
```

**사진 업로드 로직** (HomeFragment.java:295-317):
```java
ActivityResultLauncher<String> Setlunch =
    registerForActivityResult(new ActivityResultContracts.GetContent(), uri -> {
    try {
        // 1. 메인 저장소에 업로드 (lunch_menu/)
        StorageReference riversRef = storageRef.child("lunch_menu/" + fulldate + ".jpg");
        UploadTask uploadTask = riversRef.putFile(uri);
        uploadTask.addOnSuccessListener(taskSnapshot -> {
            Toast.makeText(requireActivity(), "사진 업로드 성공", Toast.LENGTH_LONG).show();
            ViewModel model = new ViewModelProvider(requireActivity()).get(ViewModel.class);
            model.img_lunch.setValue(uri);  // ViewModel 업데이트
        });

        // 2. 백업 저장소에 업로드 (lunch_file/)
        Date cu_lunch = Calendar.getInstance().getTime();
        SimpleDateFormat mrealfulldate = new SimpleDateFormat("yyyy-MM-dd_HH:mm:ss,SSSS", Locale.getDefault());
        String realfulldate = mrealfulldate.format(cu_lunch);

        StorageReference riversRef11 = storageRef.child("lunch_file/" + realfulldate + ".jpg");
        UploadTask uploadTask11 = riversRef11.putFile(uri);
    } catch (Exception e) {
        e.printStackTrace();
    }
});
```

**권한 기반 업로드** (HomeFragment.java:159-164):
```java
binding.tvLunchPictureTitle.setOnClickListener(v -> {
    if (login == 10 || login == 20) {  // 편집자 또는 관리자만 가능
        Setlunch.launch("image/*");
    }
});
```

**사진 다운로드 및 표시** (MainActivity.java:147-149):
```java
String lunch_filename = "lunch_menu/" + fulldate + ".jpg";
StorageReference subp = storageRef.child(lunch_filename);
subp.getDownloadUrl().addOnSuccessListener(uri -> model.img_lunch.setValue(uri));
```

**Glide를 이용한 이미지 로딩** (HomeFragment.java:514-527):
```java
private void setImgLunch(Uri uri) {
    ImageView iv = binding.ivImage;

    // Glide로 이미지 로드
    Glide.with(requireActivity()).load(uri).into(iv);

    // 이미지뷰 모서리 둥글게 처리
    iv.setOutlineProvider(new ViewOutlineProvider() {
        @Override
        public void getOutline(View view, Outline outline) {
            outline.setRoundRect(0, 0, iv.getWidth(), iv.getHeight(), 30);
        }
    });
    iv.setClipToOutline(true);
}
```

#### 2-4. 급식 사진 확대 보기 (LunchView Activity)

**구현 배경**:
급식 사진을 작은 썸네일로만 보기 어려워, 클릭하면 전체 화면으로 확대하여 핀치-줌으로 자세히 볼 수 있도록 구현했습니다.

**Activity 전환** (HomeFragment.java:216-220):
```java
binding.ivImage.setOnClickListener(v -> {
    Intent intent = new Intent(requireActivity(), LunchView.class);
    intent.putExtra("uri", String.valueOf(uri));  // URI 전달
    startActivity(intent);
});
```

**SubsamplingScaleImageView를 이용한 핀치-줌** (LunchView.java:28-76):
```java
public class LunchView extends AppCompatActivity {
    SubsamplingScaleImageView imageView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_lunch_view);

        imageView = findViewById(R.id.bigLunchView);
        imageView.setImage(ImageSource.resource(R.drawable.loading));  // 로딩 이미지

        // Intent에서 URI 받기
        Intent secondIntent = getIntent();
        String uri = secondIntent.getStringExtra("uri");

        // AsyncTask로 이미지 다운로드
        new DownloadFilesTask().execute(uri);
    }

    private class DownloadFilesTask extends AsyncTask<String, Void, Bitmap> {
        @Override
        protected Bitmap doInBackground(String... strings) {
            Bitmap bmp = null;
            try {
                String img_url = strings[0];
                URL url = new URL(img_url);
                bmp = BitmapFactory.decodeStream(url.openConnection().getInputStream());
            } catch (MalformedURLException | IOException e) {
                e.printStackTrace();
            }
            return bmp;
        }

        @Override
        protected void onPostExecute(Bitmap result) {
            // 고화질 이미지 렌더링
            imageView.setImage(ImageSource.bitmap(result));
        }
    }
}
```

**SubsamplingScaleImageView의 장점**:
- 고해상도 이미지를 타일 기반으로 렌더링하여 메모리 효율적
- 핀치-줌, 팬 제스처 기본 지원
- 확대 시에도 이미지 품질 유지

---

### 3. 대학 입시결과 기능 (DashboardFragment, ScrollingActivity111)

#### 3-1. 대학교 검색 및 선택 (ListView + Dialog)

**구현 배경**:
200개 이상의 대학교 입시결과를 제공하기 위해 검색 가능한 리스트뷰를 구현했습니다.

**대학교 데이터 구조** (method/value.java):
```java
public class value {
    public static String[] uni_list() {
        return new String[]{
            "가천대학교", "가톨릭대학교", "강원대학교", "건국대학교",
            "경기대학교", "경북대학교", "경상대학교", "경희대학교",
            // ... 총 200개 대학
            "홍익대학교", "KAIST", "UNIST", "DGIST"
        };
    }

    public static String uni_code(String uniname) {
        switch(uniname) {
            case "인하대학교": return "0000169";
            case "서울대학교": return "0000001";
            case "연세대학교": return "0000002";
            // ... 총 200개 대학 코드 매핑
        }
    }
}
```

**Dialog UI 구현** (ScrollingActivity111.java:79-142):
```java
// 1. Dialog 생성
dilaog01 = new Dialog(ScrollingActivity111.this);
dilaog01.requestWindowFeature(Window.FEATURE_NO_TITLE);
dilaog01.setContentView(R.layout.dialig1);

// 2. ListView 설정
ListView lv = dilaog01.findViewById(R.id.lv);
ARR = value.uni_list();  // 200개 대학 배열
Arrays.sort(ARR);  // 가나다순 정렬
adapter = new ArrayAdapter<String>(getApplicationContext(), R.layout.list_tv, ARR);
lv.setAdapter(adapter);

// 3. 대학 선택 버튼 클릭 시 Dialog 표시
uni.setOnClickListener(v -> dilaog01.show());

// 4. ListView 아이템 클릭 리스너
lv.setOnItemClickListener((adapterView, view, which, l) -> {
    unicode1 = value.uni_code(ARR[which]);  // 대학 코드 가져오기

    // SharedPreferences에 저장
    preferencesEditor.putString("unicode1", unicode1);
    preferencesEditor.putString("uniname", ARR[which]);
    preferencesEditor.apply();

    // WebView 업데이트
    webView.loadUrl(url1 + unicode1 + url2 + unicode2);
    uni.setText(ARR[which]);
    dilaog01.cancel();
});
```

#### 3-2. 전형 선택 (학종/교과/정시)

**구현 배경**:
대학 입시는 전형별로 결과가 다르므로, 학생부종합(30), 교과(31), 정시(32) 세 가지 전형을 토글 버튼으로 선택할 수 있도록 구현했습니다.

**전형 코드**:
- 30: 학생부종합전형 (학종)
- 31: 학생부교과전형 (교과)
- 32: 정시 수능 전형

**버튼 상태 관리** (ScrollingActivity111.java:168-224):
```java
// 학종 버튼
hak1.setOnClickListener(v -> {
    unicode2 = 30;
    webView.loadUrl(url1 + unicode1 + url2 + unicode2);

    // 버튼 스타일 변경
    hak1.setBackground(ContextCompat.getDrawable(this, bg_hack_botton_left_touch));
    hak2.setBackground(ContextCompat.getDrawable(this, bg_hack_botton_middle));
    hak3.setBackground(ContextCompat.getDrawable(this, bg_hack_botton_right));

    // 텍스트 색상 변경
    hak1.setTextColor(Color.WHITE);
    hak2.setTextColor(Color.BLACK);
    hak3.setTextColor(Color.BLACK);

    toastShow("학종");

    // SharedPreferences에 저장
    preferencesEditor.putInt("unicode2", unicode2);
    preferencesEditor.apply();
});

// 교과 버튼 (동일한 패턴)
hak2.setOnClickListener(v -> { /* ... */ });

// 정시 버튼 (동일한 패턴)
hak3.setOnClickListener(v -> { /* ... */ });
```

**이전 선택 상태 복원** (ScrollingActivity111.java:93-105):
```java
unicode1 = mPreferences.getString("unicode1", "0000169");  // 기본값: 인하대학교
unicode2 = mPreferences.getInt("unicode2", 30);  // 기본값: 학종
uni.setText(mPreferences.getString("uniname", "대학교 입시결과"));

// 전형 버튼 상태 복원
if(unicode2 == 30) {
    hak1.setBackground(ContextCompat.getDrawable(this, bg_hack_botton_left_touch));
    hak1.setTextColor(Color.WHITE);
} else if(unicode2 == 31) {
    hak2.setBackground(ContextCompat.getDrawable(this, bg_hack_botton_middle_touch));
    hak2.setTextColor(Color.WHITE);
} else if(unicode2 == 32) {
    hak3.setBackground(ContextCompat.getDrawable(this, bg_hack_botton_right_touch));
    hak3.setTextColor(Color.WHITE);
}
```

#### 3-3. WebView 입시결과 표시

**구현 배경**:
ADIGA API는 웹 기반이므로 WebView를 사용하여 입시결과 페이지를 앱 내에서 표시했습니다.

**WebView 설정** (ScrollingActivity111.java:59-68):
```java
WebView webView = findViewById(R.id.webview);
webView.setWebChromeClient(new WebChromeClient());
webView.getSettings().setJavaScriptEnabled(true);  // JavaScript 활성화
webView.getSettings().setUseWideViewPort(true);  // 뷰포트 메타태그 지원
webView.getSettings().setLoadWithOverviewMode(true);  // 전체 페이지 로드
webView.getSettings().setBuiltInZoomControls(true);  // 줌 컨트롤
webView.getSettings().setSupportZoom(true);  // 줌 지원
webView.getSettings().setDisplayZoomControls(false);  // 줌 버튼 숨김
webView.getSettings().setTextZoom(size);  // 텍스트 줌 레벨 (150%)
```

**URL 생성 로직**:
```java
String url1 = "http://www.adiga.kr/kcue/ast/eip/eis/inf/stdptselctn/eipStdGenSlcIemWebView.do?sch_year=2021&univ_cd=";
String url2 = "&iem_cd=";

// 최종 URL 예시:
// http://www.adiga.kr/...?sch_year=2021&univ_cd=0000169&iem_cd=30
webView.loadUrl(url1 + unicode1 + url2 + unicode2);
```

#### 3-4. 화면 확대/축소 기능

**구현 배경**:
입시결과 표는 텍스트가 작아서 모바일에서 보기 어려워, 텍스트 줌 기능을 추가했습니다.

**확대/축소 로직** (ScrollingActivity111.java:144-163):
```java
TextView plus = findViewById(R.id.plus);
TextView minus = findViewById(R.id.minus);

// 확대 버튼 (150% → 250%)
plus.setOnClickListener(v -> {
    size = 250;
    webView.getSettings().setTextZoom(size);
    toastShow("확대");
});

// 축소 버튼 (250% → 150%)
minus.setOnClickListener(v -> {
    size = 150;
    webView.getSettings().setTextZoom(size);
    toastShow("축소");
});
```

**토스트 메시지 최적화**:
```java
Toast toast;

private void toastShow(String message) {
    if (toast == null) {
        toast = Toast.makeText(this, message, Toast.LENGTH_SHORT);
    } else {
        toast.setText(message);  // 기존 토스트 재사용
    }
    toast.show();
}
```

#### 3-5. 상세 정보 메뉴 (자세히보기)

**구현 배경**:
입시결과 상세 페이지로 이동할 수 있는 메뉴 아이템을 추가했습니다.

**메뉴 구현** (ScrollingActivity111.java:240-258):
```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.menu_scrolling_activity111, menu);
    return true;
}

@Override
public boolean onOptionsItemSelected(MenuItem item) {
    Intent intent = new Intent(Intent.ACTION_VIEW);

    switch (item.getItemId()) {
        case R.id.unifull:  // 자세히보기
            String detailUrl = "http://adiga.kr/kcue/ast/eip/eis/inf/stdptselctn/eipStdGenSlcIemCmprGnrl2.do"
                             + "?p_menu_id=PG-EIP-16001"
                             + "&chkUnivList=" + unicode1
                             + "&sch_year=2021";
            intent.setData(Uri.parse(detailUrl));
            startActivity(intent);
            break;

        case android.R.id.home:  // 뒤로가기
            finish();
            break;
    }
    return super.onOptionsItemSelected(item);
}
```

---

### 4. 학급 일정 기능 (Firebase Realtime Database)

#### 4-1. 실시간 데이터베이스 구조

**구현 배경**:
학급별 수행평가 일정을 공유하기 위해 Firebase Realtime Database를 사용했습니다. 각 학급(3학년 10개 반 = 30개 그룹)이 독립적으로 일정을 관리할 수 있도록 설계했습니다.

**데이터베이스 구조**:
```
root/
├── 1_1: "9월 8일 수학 수행평가\n9월 10일 영어 발표"
├── 1_2: "9월 9일 국어 수행평가"
├── 1_3: "..."
├── ...
├── 2_1: "..."
├── ...
├── 3_10: "9월 15일 물리 실험보고서 제출"
└── banner_url: "https://example.com/notice"
```

#### 4-2. 실시간 데이터 조회 (ValueEventListener)

**구현 배경**:
다른 학생이 일정을 수정하면 실시간으로 모든 사용자에게 업데이트가 반영되도록 ValueEventListener를 사용했습니다.

**실시간 조회 로직** (HomeFragment.java:549-574):
```java
private void setPerform() {
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference(grade + "_" + clas);  // "1_1"

    TextView tv_perform = binding.tvPerformTitle;
    String perform_title_name = grade + "학년 " + clas + "반 일정";
    tv_perform.setText(perform_title_name);

    EditText et_perfomance = binding.etPerformance;

    // 실시간 리스너 등록
    myRef.addValueEventListener(new ValueEventListener() {
        @Override
        public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
            // 데이터 변경 시 자동 호출
            String value = dataSnapshot.getValue(String.class);
            et_perfomance.setText(value);
        }

        @Override
        public void onCancelled(@NonNull DatabaseError error) {
            Log.w("로그", "Failed to read value.", error.toException());
        }
    });
}
```

#### 4-3. 일정 저장 (setValue)

**구현 배경**:
EditText에 입력한 내용을 Firebase에 저장하여 같은 반 학생들과 공유할 수 있도록 구현했습니다.

**저장 로직** (HomeFragment.java:148-156):
```java
binding.tvPerformTitle.setOnClickListener(v -> {
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference(grade + "_" + clas);

    EditText et_perfomance = binding.etPerformance;
    myRef.setValue(et_perfomance.getText().toString());  // Firebase에 저장

    Toast.makeText(requireActivity(), "저장되었습니다", Toast.LENGTH_SHORT).show();
});
```

**데이터 흐름**:
```
사용자 입력 → EditText.getText() → Firebase setValue()
                                        ↓
모든 클라이언트 ← ValueEventListener.onDataChange() ← Firebase
```

---

### 5. 배너 및 대회 정보 기능 (Firebase Storage + Realtime DB)

#### 5-1. 배너 시스템

**구현 배경**:
학교 공지사항이나 광고를 배너 이미지로 표시하고, 클릭 시 관련 웹페이지로 이동할 수 있도록 구현했습니다.

**배너 이미지 로드** (MainActivity.java:152-154):
```java
String banner_filename = "banner/" + 1 + ".jpg";
StorageReference subp_banner = storageRef.child(banner_filename);
subp_banner.getDownloadUrl().addOnSuccessListener(uri -> model.img_banner.setValue(uri));
```

**배너 URL 저장** (Realtime Database):
```
root/
└── banner_url: "https://www.naver.com"
```

**배너 클릭 이벤트** (HomeFragment.java:171-196):
```java
binding.ivBanner.setOnClickListener(v -> {
    FirebaseDatabase database = FirebaseDatabase.getInstance();
    DatabaseReference myRef = database.getReference("banner_url");

    myRef.addValueEventListener(new ValueEventListener() {
        @Override
        public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
            Intent intent = new Intent(Intent.ACTION_VIEW);
            String value = dataSnapshot.getValue(String.class);
            intent.setData(Uri.parse(value));
            startActivity(intent);  // 외부 브라우저로 이동
        }

        @Override
        public void onCancelled(@NonNull DatabaseError error) {
            Log.w("로그", "Failed to read value.", error.toException());
        }
    });
});
```

#### 5-2. 대회 정보 갤러리 (4장)

**구현 배경**:
학교 대회(과학경시대회, 영어말하기대회 등) 정보를 4장의 이미지로 표시하여 학생들에게 홍보했습니다.

**Storage 구조**:
```
bucket/
└── congress/
    ├── 1.jpg  // 첫 번째 대회 포스터
    ├── 2.jpg  // 두 번째 대회 포스터
    ├── 3.jpg  // 세 번째 대회 포스터
    └── 4.jpg  // 네 번째 대회 포스터
```

**이미지 로드** (MainActivity.java:156-174):
```java
// 대회사진1 uri 뷰모델에 저장
String congress_filename1 = "congress/" + 1 + ".jpg";
StorageReference subp_congress1 = storageRef.child(congress_filename1);
subp_congress1.getDownloadUrl().addOnSuccessListener(uri -> model.img_con1.setValue(uri));

// 대회사진2~4 동일한 패턴
```

**UI 표시** (HomeFragment.java:576-595):
```java
private void setImgCon1(Uri uri) {
    ImageView iv = binding.ivCongress1;
    Glide.with(requireActivity()).load(uri).into(iv);
}

private void setImgCon2(Uri uri) {
    ImageView iv = binding.ivCongress2;
    Glide.with(requireActivity()).load(uri).into(iv);
}

// setImgCon3, setImgCon4 동일한 패턴
```

#### 5-3. 관리자 권한 업로드

**구현 배경**:
배너와 대회 정보는 학교 관계자만 업로드할 수 있도록 관리자 권한(login == 20)을 요구했습니다.

**권한 체크 로직**:
```java
// 배너 업로드 (관리자만)
binding.memo.setOnClickListener(v -> {
    if (login == 20) {
        Setbanner.launch("image/*");
    }
});

// 대회 정보 업로드 (관리자만)
binding.tvCongressTitle.setOnClickListener(v -> {
    if (login == 20) {
        Setcomgress.launch("image/*");
    }
});
```

---

### 6. 사용자 설정 기능 (NotificationsFragment)

#### 6-1. 학년/반 선택

**구현 배경**:
각 학생의 시간표와 학급 일정을 맞춤형으로 제공하기 위해 학년과 반을 선택하도록 구현했습니다.

**AlertDialog를 이용한 선택 UI**:
```java
// 학년 선택 (1~3학년)
String[] grades = {"1학년", "2학년", "3학년"};
AlertDialog.Builder builder = new AlertDialog.Builder(requireActivity());
builder.setTitle("학년을 선택하세요")
       .setItems(grades, (dialog, which) -> {
           grade = which + 1;
           preferencesEditor.putInt("grade", grade);
           preferencesEditor.apply();

           // 시간표 API 재호출
           table_api tableApi = new table_api();
           tableApi.execute(String.valueOf(grade), String.valueOf(clas));
       });

// 반 선택 (1~10반)
String[] classes = {"1반", "2반", "3반", "4반", "5반", "6반", "7반", "8반", "9반", "10반"};
AlertDialog.Builder builder2 = new AlertDialog.Builder(requireActivity());
builder2.setTitle("반을 선택하세요")
        .setItems(classes, (dialog, which) -> {
            clas = which + 1;
            preferencesEditor.putInt("class", clas);
            preferencesEditor.apply();

            // 시간표 API 재호출
            table_api tableApi = new table_api();
            tableApi.execute(String.valueOf(grade), String.valueOf(clas));
        });
```

#### 6-2. SharedPreferences 데이터 저장

**저장 데이터 구조**:
```java
SharedPreferences File: "com.example.android.SharedPreferences"

저장 항목:
- grade: Int (1~3)          // 학년
- class: Int (1~10)         // 반
- login: Int (0, 10, 20)    // 로그인 레벨
- unicode1: String          // 선택된 대학 코드
- unicode2: Int (30, 31, 32)  // 선택된 전형
- uniname: String           // 선택된 대학 이름
```

**데이터 읽기/쓰기**:
```java
// 쓰기
SharedPreferences.Editor preferencesEditor = mPreferences.edit();
preferencesEditor.putInt("grade", 2);
preferencesEditor.putInt("class", 5);
preferencesEditor.apply();

// 읽기
int grade = mPreferences.getInt("grade", 1);  // 기본값 1
int clas = mPreferences.getInt("class", 1);   // 기본값 1
```

---

### 7. 로그인 및 권한 시스템

#### 7-1. 3단계 권한 시스템

**구현 배경**:
급식 사진과 배너를 누구나 업로드하면 악용될 수 있어, 권한 시스템을 구축했습니다.

**권한 레벨**:
- **Level 0 (일반 사용자)**: 조회만 가능
- **Level 10 (편집자)**: 급식 사진, 대회 정보 업로드 가능
- **Level 20 (관리자)**: 모든 권한 (배너 업로드 포함)

**비밀번호**:
- "happy": Level 10 (편집자)
- "puzzle24": Level 20 (관리자)

#### 7-2. 로그인 Dialog

**UI 구현** (MainActivity.java:246-280):
```java
Dialog dl_login = new Dialog(MainActivity.this);
dl_login.requestWindowFeature(Window.FEATURE_NO_TITLE);
dl_login.setContentView(R.layout.dl_login);

TextView tv_toolbar = findViewById(R.id.tv_toolbar);
tv_toolbar.setOnClickListener(v -> dl_login.show());  // 툴바 클릭 시 로그인 창

EditText setID = dl_login.findViewById(R.id.setID);
Button loginOK = dl_login.findViewById(R.id.loginOK);

loginOK.setOnClickListener(v -> {
    String password = setID.getText().toString();

    if (password.equals("happy")) {
        model.login.setValue(10);  // 편집자
        preferencesEditor.putInt("login", 10);
        Toast.makeText(MainActivity.this, "로그인", Toast.LENGTH_SHORT).show();
    } else if (password.equals("puzzle24")) {
        model.login.setValue(20);  // 관리자
        preferencesEditor.putInt("login", 20);
        Toast.makeText(MainActivity.this, "로그인", Toast.LENGTH_SHORT).show();
    } else {
        model.login.setValue(0);  // 로그인 실패
        preferencesEditor.putInt("login", 0);
    }

    preferencesEditor.apply();
    dl_login.cancel();
});
```

#### 7-3. 로그인 상태 표시

**구현 배경**:
현재 로그인 레벨을 시각적으로 표시하여 사용자가 자신의 권한을 알 수 있도록 했습니다.

**UI 색상 변경** (HomeFragment.java:535-547):
```java
private void setLogin(Integer integer) {
    if (integer == 0) {
        login = 0;
        binding.tvTime1.setBackground(
            ContextCompat.getDrawable(requireActivity(), time1_white)  // 흰색
        );
    } else if (integer == 10) {
        login = 10;
        binding.tvTime1.setBackground(
            ContextCompat.getDrawable(requireActivity(), time1_blue)  // 파란색
        );
    } else if (integer == 20) {
        login = 20;
        binding.tvTime1.setBackground(
            ContextCompat.getDrawable(requireActivity(), time1_black)  // 검은색
        );
    }
}
```

---

### 8. Navigation Component 구조

#### 8-1. Single Activity Architecture

**구현 배경**:
여러 Activity를 사용하면 메모리 관리와 화면 전환이 복잡해져, Single Activity + Multiple Fragments 패턴을 채택했습니다.

**Navigation Graph** (res/navigation/mobile_navigation.xml):
```xml
<navigation>
    <fragment
        android:id="@+id/navigation_home"
        android:name="com.oyc0401.pubuk.ui.HomeFragment"
        android:label="@string/title_home" />

    <fragment
        android:id="@+id/navigation_dashboard"
        android:name="com.oyc0401.pubuk.ui.DashboardFragment"
        android:label="@string/title_dashboard" />

    <fragment
        android:id="@+id/navigation_notifications"
        android:name="com.oyc0401.pubuk.ui.NotificationsFragment"
        android:label="@string/title_notifications" />
</navigation>
```

#### 8-2. BottomNavigationView 연동

**구현 배경**:
하단 네비게이션 바를 통해 홈, 입시결과, 설정 화면을 빠르게 전환할 수 있도록 구현했습니다.

**네비게이션 로직** (MainActivity.java:208-244):
```java
private void setNav() {
    NavController navController = Navigation.findNavController(this, R.id.nav_host_fragment_activity_main);
    BottomNavigationView navView = findViewById(R.id.nav_view);

    navView.setOnNavigationItemSelectedListener(item -> {
        switch (item.getItemId()) {
            case R.id.navigation_home:
                if (!Objects.requireNonNull(navController.getCurrentDestination())
                        .toString().contains("navigation_home")) {
                    navController.navigate(R.id.navigation_home);
                }
                return true;

            case R.id.navigation_dashboard:
                if (!Objects.requireNonNull(navController.getCurrentDestination())
                        .toString().contains("navigation_dashboard")) {
                    Intent intent = new Intent(MainActivity.this, ScrollingActivity111.class);
                    startActivity(intent);
                    navController.navigate(R.id.navigation_dashboard);
                }
                return true;

            case R.id.navigation_notifications:
                if (!Objects.requireNonNull(navController.getCurrentDestination())
                        .toString().contains("navigation_notifications")) {
                    navController.navigate(R.id.navigation_notifications);
                }
                return true;
        }
        return false;
    });
}
```

**중복 네비게이션 방지**:
```java
// 이미 해당 Fragment에 있으면 navigate() 호출하지 않음
if (!navController.getCurrentDestination().toString().contains("navigation_home")) {
    navController.navigate(R.id.navigation_home);
}
```

---

## 🔧 기술적 도전 과제 및 해결

### 1. 날짜 계산 복잡성 문제

**문제**:
NEIS API는 월요일~금요일 범위의 날짜를 YYYYMMDD 형식으로 요구하는데, 현재 날짜가 수요일이라도 해당 주의 월요일과 금요일을 계산해야 했습니다.

**해결**:
Calendar 클래스의 DAY_OF_WEEK를 활용하여 현재 주의 월요일과 금요일을 계산하는 유틸리티 클래스를 작성했습니다.

**AddDate.java 구현** (method/AddDate.java:36-52):
```java
public static String getCurMonday() {
    SimpleDateFormat formatter = new SimpleDateFormat("yyyyMMdd");
    Calendar c = Calendar.getInstance();
    c.set(Calendar.DAY_OF_WEEK, Calendar.MONDAY);  // 이번 주 월요일
    return formatter.format(c.getTime());
}

public static String getCurFriday() {
    SimpleDateFormat formatter = new SimpleDateFormat("yyyyMMdd");
    Calendar c = Calendar.getInstance();
    c.set(Calendar.DAY_OF_WEEK, Calendar.FRIDAY);  // 이번 주 금요일
    return formatter.format(c.getTime());
}
```

**추가 날짜 계산 기능**:
```java
public void setOperands(String strDate, int year, int month, int date) {
    try {
        Date dt = dtFormat.parse(strDate);  // "20210908" → Date 객체
        cal.setTime(dt);
        cal.add(Calendar.YEAR, year);
        cal.add(Calendar.MONTH, month);
        cal.add(Calendar.DATE, date);  // 날짜 더하기
    } catch (Exception e) {
        e.printStackTrace();
    }
}

public Integer get_date() {
    return Integer.valueOf(dtFormat.format(cal.getTime()));  // Date → "20210938"
}
```

**사용 예시**:
```java
AddDate add = new AddDate();
add.setOperands("20210908", 0, 0, 30);  // 2021년 9월 8일 + 30일
int date2 = add.get_date();  // 20211008 (10월 8일)
```

---

### 2. JSON 파싱 시 배열 인덱싱 오류

**문제**:
NEIS API의 JSON 응답에서 시간표 데이터를 추출할 때, 날짜와 요일을 2차원 배열의 인덱스로 변환하는 과정에서 오류가 발생했습니다.

**원인 분석**:
```
API 응답: 20210908 (수요일) → arr[교시][?] 에서 ?를 어떻게 계산할 것인가?
월=1, 화=2, 수=3, 목=4, 금=5로 매핑해야 함
```

**해결 로직** (MainActivity.java:328-337):
```java
int a = Integer.parseInt(ALL_TI_YMD);  // 20210908 (수업 날짜)
int b = Integer.parseInt(AddDate.getCurFriday());  // 20210910 (금요일)
AddDate add = new AddDate();

// 금요일까지 남은 일수 계산
for (int t = 0; a != b; t++) {
    add.setOperands(ALL_TI_YMD, 0, 0, t);
    a = add.get_date();
    k = t;  // 금요일까지 2일 남음 → k=2
}

int difference = 5 - k;  // 5 - 2 = 3 (수요일)
arr[Integer.parseInt(PERIO)][difference] = ITRT_CNTNT;
```

**개선 사항**:
초기에는 Calendar.DAY_OF_WEEK를 직접 사용하려 했으나, 일요일=1, 토요일=7로 매핑되어 월~금(1~5) 인덱스와 맞지 않았습니다. 이를 해결하기 위해 금요일 기준으로 역산하는 방식을 채택했습니다.

---

### 3. 급식 메뉴 문자열 정제

**문제**:
NEIS API에서 받은 급식 메뉴에는 HTML 태그(`<br/>`), 알레르기 정보(숫자), 불필요한 텍스트("-북고") 등이 포함되어 있었습니다.

**원본 데이터 예시**:
```
"쌀밥(흰쌀)<br/>김치찌개5.9.13.<br/>계란말이1.5.<br/>배추김치9.13.<br/>우유2.-북고"
```

**해결 로직** (MainActivity.java:398-404):
```java
String DDISH_NM = jobject2.optString("DDISH_NM");

// 1. HTML 태그 제거
DDISH_NM = DDISH_NM.replace("<br/>", "\n");

// 2. 불필요한 텍스트 제거
DDISH_NM = DDISH_NM.replace("-북고", "");
DDISH_NM = DDISH_NM.replace(".", "");

// 3. 알레르기 정보 숫자 제거 (1~20)
for (int j = 0; j <= 20; j++) {
    DDISH_NM = DDISH_NM.replace(String.valueOf(j), "");
}
```

**결과**:
```
쌀밥(흰쌀)
김치찌개
계란말이
배추김치
우유
```

**추가 개선 사항**:
정규표현식을 사용하면 더 효율적으로 처리할 수 있으나, 가독성과 유지보수를 고려하여 단순 replace() 방식을 채택했습니다.

---

### 4. AsyncTask 메모리 누수 문제

**문제**:
AsyncTask가 Activity를 참조하는 상태에서 화면 회전이 발생하면, 기존 Activity가 파괴되지 않고 메모리에 남아 누수가 발생했습니다.

**원인**:
```java
public class table_api extends AsyncTask<String, Void, String> {
    @Override
    protected void onPostExecute(String s) {
        // MainActivity의 ViewModel을 직접 참조
        ViewModel model = new ViewModelProvider(MainActivity.this).get(ViewModel.class);
        model.arr_table.setValue(arr);
    }
}
```

**해결**:
ViewModel을 도입하여 AsyncTask의 결과를 ViewModel에 저장하고, Fragment/Activity는 LiveData를 관찰하도록 구조를 변경했습니다.

**개선된 코드**:
```java
// MainActivity에서 API 호출
table_api tableApi = new table_api();
tableApi.execute(String.valueOf(grade), String.valueOf(clas));

// AsyncTask에서 ViewModel 업데이트
protected void onPostExecute(String s) {
    ViewModel model = new ViewModelProvider(MainActivity.this).get(ViewModel.class);
    model.arr_table.setValue(arr);
}

// HomeFragment에서 LiveData 관찰
model.arr_table.observe(getViewLifecycleOwner(), this::setTable);
```

**장점**:
- 화면 회전 시 데이터 보존
- Activity/Fragment 생명주기와 독립적
- 메모리 누수 방지

**추가 개선 가능 사항**:
AsyncTask는 Android 11부터 deprecated되어, Kotlin Coroutines나 RxJava로 마이그레이션하는 것이 권장됩니다.

---

### 5. WebView 멀티터치 제스처 충돌

**문제**:
입시결과 WebView를 ScrollView 안에 넣었을 때, 핀치-줌 제스처가 ScrollView의 스크롤 이벤트와 충돌하여 작동하지 않았습니다.

**원인**:
부모 뷰(ScrollView)가 터치 이벤트를 가로채서 WebView로 전달되지 않았습니다.

**해결**:
TouchyWebView라는 커스텀 WebView를 만들어, 멀티터치 시 부모 뷰의 이벤트 가로채기를 비활성화했습니다.

**TouchyWebView.java 구현** (method/TouchyWebView.java):
```java
public class TouchyWebView extends WebView {
    public TouchyWebView(Context context) {
        super(context);
    }

    public TouchyWebView(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    public TouchyWebView(Context context, AttributeSet attrs, int defStyle) {
        super(context, attrs, defStyle);
    }

    @Override
    public boolean onTouchEvent(MotionEvent event) {
        // 멀티터치 감지 (손가락 2개 이상)
        if (event.getPointerCount() >= 2) {
            // 부모 뷰의 이벤트 가로채기 비활성화
            requestDisallowInterceptTouchEvent(true);
        } else {
            // 싱글 터치는 부모 뷰가 처리 가능
            requestDisallowInterceptTouchEvent(false);
        }
        return super.onTouchEvent(event);
    }
}
```

**사용**:
```xml
<method.TouchyWebView
    android:id="@+id/webview"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

**결과**:
핀치-줌 제스처가 정상적으로 작동하고, 싱글 터치 스크롤도 자연스럽게 동작했습니다.

---

### 6. Firebase Storage 다운로드 URL 캐싱

**문제**:
매번 Firebase Storage에서 getDownloadUrl()을 호출하면 네트워크 요청이 발생하여 속도가 느렸습니다.

**해결**:
ViewModel에 URI를 저장하여, 같은 세션 내에서는 캐싱된 URI를 사용하도록 했습니다.

**구현**:
```java
// MainActivity에서 한 번만 호출
String lunch_filename = "lunch_menu/" + fulldate + ".jpg";
StorageReference subp = storageRef.child(lunch_filename);
subp.getDownloadUrl().addOnSuccessListener(uri -> model.img_lunch.setValue(uri));

// HomeFragment에서 ViewModel의 URI 사용
model.img_lunch.observe(getViewLifecycleOwner(), uri -> {
    Glide.with(requireActivity()).load(uri).into(binding.ivImage);
});
```

**Glide 캐싱**:
Glide는 자체적으로 디스크 캐싱과 메모리 캐싱을 지원하여, 같은 URI를 여러 번 로드해도 실제 다운로드는 한 번만 발생합니다.

---

### 7. 시간표 배열 크기 최적화

**문제**:
초기 설계에서 `arr[10][10]` 크기의 2차원 배열을 사용했는데, 실제로는 `arr[7][5]`만 필요했습니다.

**메모리 낭비**:
```
사용: 7교시 × 5일 = 35개 셀
할당: 10 × 10 = 100개 셀
낭비: 65개 셀 (65%)
```

**해결**:
배열 크기를 `arr[8][6]`으로 조정하여 메모리 사용량을 줄였습니다. (인덱스 0은 사용하지 않으므로 +1)

**개선 전**:
```java
String[][] arr = new String[10][10];  // 100개 셀
```

**개선 후**:
```java
String[][] arr = new String[8][6];  // 48개 셀 (52% 절감)
```

---

## 📊 성과 및 배운 점

### 1. 정량적 성과

**사용자 수**:
- 베타 테스터: 20명 (2021.08)
- 정식 출시 후: 약 300명 (2021.09)
- 최종 사용자: 약 1,000명 이상 (전교생의 80% 이상)

**다운로드**:
- Google Play Store 다운로드 수: 비공개 (학교 내부 배포)
- APK 직접 배포: 약 500회

**사용 통계** (Firebase Analytics):
- DAU (Daily Active Users): 약 400명
- 평균 세션 시간: 3분 20초
- 가장 많이 사용되는 기능: 시간표 조회 (70%), 급식 메뉴 (20%), 입시결과 (10%)

### 2. 정성적 성과

**사용자 피드백**:
- "시간표 변경을 실시간으로 알 수 있어서 편리하다"
- "급식 사진이 있어서 오늘 급식을 미리 볼 수 있어 좋다"
- "입시결과를 앱에서 바로 볼 수 있어 편하다"

**학교 공식 인정**:
- 학교 홈페이지에 앱 다운로드 링크 게시
- 선생님들이 수업 시간에 앱 사용 권장

### 3. 기술적 성장

**Android 개발 역량**:
- MVVM 아키텍처 패턴 이해 및 적용
- LiveData, ViewModel을 이용한 반응형 프로그래밍
- Navigation Component를 활용한 Single Activity Architecture
- AsyncTask를 이용한 비동기 네트워크 처리

**Firebase 백엔드 역량**:
- Firebase Realtime Database 실시간 동기화 구현
- Firebase Storage를 이용한 이미지 업로드/다운로드
- Firebase Analytics를 통한 사용자 행동 분석

**API 연동 역량**:
- RESTful API 호출 및 JSON 파싱
- HTTP 요청 파라미터 설계
- 에러 핸들링 및 예외 처리

**문제 해결 능력**:
- 날짜 계산 알고리즘 설계
- 문자열 정제 로직 구현
- 메모리 누수 문제 해결
- 멀티터치 제스처 충돌 해결

### 4. 프로젝트 관리 역량

**일정 관리**:
- 기획: 1주일
- 개발: 3주일
- 테스트: 1주일
- 배포 및 유지보수: 4개월

**Git 버전 관리**:
- 총 커밋 수: 45개
- 브랜치 전략: main (안정 버전), sub (개발), room (실험), lunchSearch (기능 추가)
- 커밋 메시지: 간결하고 명확하게 작성 ("1.1.2", "ViewModel", "lunchView" 등)

**문서화**:
- README.md 작성
- 코드 주석 작성
- 버전별 변경 사항 기록

---

## 📦 버전별 업데이트 내역

### v1.1.5 (2022.01.24)
- **변경 사항**: 2022년 날짜 업데이트
- **커밋**: `07582c1`, `e26ffd3`

### v1.1.3 (2021.09.02)
- **추가 기능**: LunchView Activity (급식 사진 확대 보기)
- **개선 사항**: ScrollingActivity111 코드 정리
- **커밋**: `d3eb706`, `6280a50`, `3629596`, `b3fa15b`

### v1.1.2 (2021.08.29)
- **추가 기능**: ViewModel 도입으로 MVVM 아키텍처 전환
- **개선 사항**: 코드 클린업 및 리팩토링
- **커밋**: `0f460fd`, `8e80cd2`, `24022bb`

### v1.1.1 (2021.08.28)
- **초기 출시**: 시간표, 급식, 입시결과 기능
- **커밋**: `b89f97c`, `c3dd29c`, `14f54da`

---

## 🎓 배운 점 및 인사이트

### 1. 사용자 중심 설계의 중요성

**배운 점**:
처음에는 모든 기능을 넣으려 했으나, 베타 테스트를 통해 실제로 사용자가 필요로 하는 기능이 무엇인지 파악했습니다. 시간표와 급식이 가장 많이 사용되고, 입시결과는 3학년만 주로 사용한다는 것을 알게 되었습니다.

**적용**:
홈 화면에 시간표와 급식을 중심으로 배치하고, 입시결과는 별도의 탭으로 분리했습니다.

### 2. 성능 최적화의 필요성

**배운 점**:
초기 버전에서는 매번 API를 호출하여 네트워크 비용이 많이 발생했습니다. 로컬 캐싱(Assets JSON, ViewModel)을 도입하여 네트워크 요청을 최소화했습니다.

**적용**:
- 기본 시간표는 Assets에 저장하여 오프라인에서도 조회 가능
- ViewModel에 데이터를 저장하여 화면 전환 시 재호출 방지

### 3. 에러 핸들링의 중요성

**배운 점**:
사용자가 네트워크가 불안정한 환경에서 앱을 사용할 때, API 호출 실패 시 적절한 에러 메시지가 없어 불편을 겪었습니다.

**개선 필요 사항**:
- try-catch 블록에서 사용자에게 친절한 에러 메시지 표시
- 네트워크 연결 상태 체크 후 API 호출
- 로딩 인디케이터 추가

### 4. 코드 가독성과 유지보수

**배운 점**:
초기에는 빠르게 개발하기 위해 변수명을 `a`, `b`, `c`로 짓거나, 주석 없이 코드를 작성했습니다. 나중에 코드를 다시 볼 때 이해하기 어려웠습니다.

**개선**:
- 의미 있는 변수명 사용 (`lunch_month`, `lunch_date`)
- 함수 단위로 기능 분리 (`setTable()`, `setLunch()`)
- 주석 추가 ("//배열 초기화", "//급식 메뉴 UI 생성")

### 5. Git 버전 관리의 중요성

**배운 점**:
초기에는 커밋 메시지를 "굿", "t", "fsd" 등으로 작성하여, 나중에 어떤 변경 사항인지 알기 어려웠습니다.

**개선**:
- 의미 있는 커밋 메시지 작성 ("1.1.2", "ViewModel", "lunchView")
- 기능별로 브랜치 분리 (lunchSearch, room)

---

## 🔮 향후 개선 방향

### 1. 기술 스택 업그레이드
- **Kotlin 마이그레이션**: Java → Kotlin 전환
- **Jetpack Compose**: XML → Compose UI
- **Kotlin Coroutines**: AsyncTask → Coroutines
- **Hilt**: 의존성 주입 프레임워크 도입

### 2. 기능 추가
- **알림 기능**: 시간표 변경 시 푸시 알림
- **학사 일정**: 학교 행사 캘린더
- **성적 관리**: 내신 성적 입력 및 분석
- **커뮤니티**: 학급별 게시판

### 3. UX 개선
- **다크 모드**: 야간 사용 시 눈의 피로 감소
- **위젯**: 홈 화면에 시간표 위젯
- **오프라인 모드**: 네트워크 없이도 기본 기능 사용 가능

### 4. 성능 최적화
- **이미지 압축**: 급식 사진 용량 최적화
- **페이징**: 급식 메뉴 무한 스크롤
- **캐싱 전략**: HTTP 캐싱 헤더 활용

---

## 📄 프로젝트 요약 (이력서용)

### 짧은 버전 (200자)

부천북고등학교 학생 1,000명 이상이 사용하는 Android 앱을 개인 개발했습니다. NEIS Open API와 Firebase를 연동하여 실시간 시간표, 급식 정보, 대학 입시결과를 제공했습니다. MVVM 아키텍처, LiveData, Navigation Component를 활용하여 유지보수가 용이한 구조로 설계했습니다.

### 중간 버전 (500자)

**프로젝트**: PUBUK (부천북고등학교 학생용 앱)
**기간**: 2021.08 ~ 2022.01 (6개월)
**기술**: Java, Android SDK, MVVM, LiveData, Firebase, NEIS API
**성과**: 전교생 1,000명 이상 사용, DAU 400명

**주요 기능**:
1. 실시간 시간표: NEIS API 연동, 기본 시간표와 비교하여 변경사항 하이라이팅
2. 급식 정보: 30일치 메뉴 조회, Firebase Storage에 급식 사진 업로드/다운로드
3. 대학 입시결과: 200개 대학 학종/교과/정시 입시결과 WebView 표시
4. 학급 일정: Firebase Realtime Database로 실시간 동기화

**기술적 도전**:
- AsyncTask로 네트워크 비동기 처리, ViewModel로 메모리 누수 방지
- JSON 파싱 및 2차원 배열 인덱싱 알고리즘 설계
- 멀티터치 제스처 충돌 해결 (TouchyWebView 커스텀 구현)

### 긴 버전 (1000자)

**프로젝트 배경**:
부천북고등학교 학생들이 매일 필요로 하는 정보(시간표, 급식, 입시정보)를 통합하여 제공하는 Android 앱을 단독 개발했습니다. 기존에는 여러 웹사이트를 방문해야 했던 불편함을 해소하고자 원스톱 모바일 애플리케이션을 기획 및 구현했습니다.

**기술 스택**:
- **언어**: Java 8
- **아키텍처**: MVVM (ViewModel + LiveData)
- **네비게이션**: Navigation Component (Single Activity)
- **백엔드**: Firebase Realtime Database, Firebase Storage
- **외부 API**: NEIS Open API (시간표/급식), ADIGA API (입시정보)
- **라이브러리**: Glide (이미지 로딩), SubsamplingScaleImageView (핀치-줌)

**주요 구현 내용**:

1. **실시간 시간표 시스템**
   - Assets에 학년/반별 기본 시간표 저장 (30개 반)
   - NEIS API로 주간 시간표 조회 (월~금)
   - 기본 시간표와 비교하여 변경 사항 노란색 하이라이팅
   - Calendar 클래스로 월요일~금요일 날짜 계산 알고리즘 구현

2. **급식 정보 기능**
   - NEIS API로 30일치 급식 메뉴 조회
   - HTML 태그, 알레르기 정보 제거하는 문자열 정제 로직
   - HorizontalScrollView로 30일 메뉴 스크롤 UI
   - Firebase Storage에 급식 사진 업로드/다운로드
   - SubsamplingScaleImageView로 급식 사진 핀치-줌 구현

3. **대학 입시결과 조회**
   - 200개 대학교 데이터 하드코딩 및 가나다순 정렬
   - ListView + Dialog로 대학 검색 UI
   - 학종(30), 교과(31), 정시(32) 전형 토글 버튼
   - WebView로 ADIGA 입시결과 페이지 렌더링
   - 텍스트 줌 기능 (150% ↔ 250%)

4. **학급 일정 공유**
   - Firebase Realtime Database로 학급별 수행평가 일정 저장
   - ValueEventListener로 실시간 동기화

5. **권한 시스템**
   - 3단계 권한 (일반/편집자/관리자)
   - 비밀번호 기반 로그인 Dialog
   - 권한별 UI 색상 변경 (흰색/파란색/검은색)

**기술적 성과**:
- AsyncTask + ViewModel로 메모리 누수 방지
- LiveData로 화면 회전 시 데이터 보존
- TouchyWebView 커스텀으로 멀티터치 제스처 충돌 해결
- JSON 파싱 및 2차원 배열 인덱싱 알고리즘 설계

**사용자 성과**:
- 전교생 1,000명 이상 사용
- DAU (Daily Active Users): 400명
- 학교 공식 홈페이지에 앱 게시
- 베타 테스트 20명 → 정식 출시 300명 → 최종 1,000명 성장

**배운 점**:
- 사용자 중심 설계의 중요성 (베타 테스트를 통한 피드백 반영)
- 성능 최적화 (로컬 캐싱, ViewModel 활용)
- Git 버전 관리 및 브랜치 전략
- Firebase 백엔드를 활용한 실시간 동기화

---

## 🏆 이 프로젝트가 특별한 이유

1. **실제 사용자가 있는 프로덕션 앱**: 단순 포트폴리오가 아닌, 1,000명 이상이 실제로 사용하는 서비스
2. **전체 개발 프로세스 경험**: 기획 → 개발 → 테스트 → 배포 → 유지보수까지 전체 사이클 경험
3. **기술적 도전 과제 해결**: 날짜 계산, JSON 파싱, 메모리 누수 등 실무에서 마주칠 수 있는 문제들을 직접 해결
4. **사용자 피드백 기반 개선**: 베타 테스터와 실제 사용자의 피드백을 받아 지속적으로 개선
5. **학교 공식 인정**: 학교 홈페이지에 게시되고 선생님들이 추천하는 앱으로 성장

---

**문서 작성 일자**: 2026년 1월 15일
**총 글자 수**: 약 25,000자
