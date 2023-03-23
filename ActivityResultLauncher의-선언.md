## 설명
Activity의 테마를 Theme.%.Dialog로 바꿔 Dialog처럼 띄우고, 거기서 한번더 다른 Activity를 Dialog로 띄우려면 기존 onCreate 밖에다가 registerForActivityResult를 선언하면 오류가 난다.

## Activity
``` java
@Override
public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
    View v = inflater.inflate(R.layout.fragment_timer_menu, container, false);
    ActivityResultLauncher bLauncher = registerForActivityResult(new ActivityResultContracts.StartActivityForResult(), result -> {
        Intent getTScenIntent = result.getData();
        if(result.getResultCode() == Activity.RESULT_OK) {
            RESULT_OK란 신호 일때 할 로직
        }
    }
}
```