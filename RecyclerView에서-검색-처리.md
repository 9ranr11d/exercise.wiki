## 설명
이전 기록과 오늘 기록의 차이를 쉽게 보기 위해서 검색 기능을 추가했다. 쉬운 비교를 위해 RecyclerView에 검색 기능을 추가하기로 했고, 검색할 대상은 운동 이름이다. 검색 창에 한 글자를 입력 시 마다 해당하는 글자가 들어간 모든 기록들로 새로 RecyclerView를 만들어 목록에 띄운다.

## 앱 상 이미지

![기록검색](https://user-images.githubusercontent.com/116334843/227137062-39c8cbd8-afc1-4631-91be-dbab59173b9d.jpg)

## DBManagePopup

``` java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_dbmanage_popup);
    //searchView
    nameSearch = findViewById(R.id.manageNameSearch);

    nameSearch.setOnQueryTextListener(new SearchView.OnQueryTextListener() {
        @Override
        public boolean onQueryTextSubmit(String s) {
            return false;
        }

        @Override
        public boolean onQueryTextChange(String s) {                    //searchView의 텍스트 변화감지
            makeRecycler(MainActivity.exerciseDAO.searchNameObj(s));    //현재 searchView의 텍스트로
            return false;                                               //같은 이름의 리스트를 표시
        }
    });
    makeRecycler(MainActivity.exerciseDAO.exerciseList);                //처음에는 모든 리스트 표시
}
//리사이클뷰 생성
private void makeRecycler(ArrayList<Exercise> list) {
    RecyclerView recyclerView = findViewById(R.id.recyclerView);
    LinearLayoutManager linearLayoutManager = new LinearLayoutManager((Context) this);
    recyclerView.setLayoutManager(linearLayoutManager);
    listAdapter = new DBListAdapter(list);
    recyclerView.setAdapter(listAdapter);

    listAdapter.setItemClickListener(new DBListAdapter.OnItemClickListener() {
        @Override
        public void onClick(Exercise target, int position) {
            Intent intentOfClicked = new Intent(getApplication(), PopupActivity.class);
            intentOfClicked.putExtra("IS_ADD_FLAG", false);
            intentOfClicked.putExtra("IS_ONLY_READ", true);
            intentOfClicked.putExtra("SELECTED_DATE", target.getDate());
            intentOfClicked.putExtra("SEQ", target.getSeq());
            intentOfClicked.putExtra("TYPE", target.getType());
            intentOfClicked.putExtra("NAME", target.getName());
            intentOfClicked.putExtra("SET_NUM", target.getSetNum());
            intentOfClicked.putExtra("VOLUME", target.getVolume());
            intentOfClicked.putExtra("NUMBER", target.getNumber());

            launcher.launch(intentOfClicked);
        }
    });
}
```

## ExerciseDAO
``` java
//이름과 일치하는 객체목록 내보내기
public ArrayList<Exercise> searchNameObj(String str) {
    ArrayList<Exercise> resultList = new ArrayList<>();
    for(Exercise exercise : exerciseList) {
        if(exercise.getName().toLowerCase().contains(str))      //포함되는 단어 모두
        resultList.add(exercise);
    }

    return resultList;
}
```