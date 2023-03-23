## 설명
RecyclerView의 구조 상 목록을 재활용하기에 임의의 목록의 CheckBox를 체크 했을 때 해당 목록이 재활용돼서 만들어진 새로운 목록의 CheckBox가 체크돼서 CheckBox의 본질이 흐려지지 않도록 CheckBox 체크 시 목록의 순서를 key로 삼고, seq를 value를 삼은 Map을 만들고, Map을 기반으로 CheckBox의 체크 여부를 결정했다.

## DBListAdapter.java
``` java
private ArrayList<Exercise> localDataSet;
private HashMap<Integer, String> checkedMap = new HashMap<>();  //해당 행의 체크 여부
private HashMap<Integer, String> allListMap = new HashMap<>();  //모든 행의 기록
//목록에 삽입할 데이터리스트
public DBListAdapter(ArrayList<Exercise> dataSet) {
    localDataSet = dataSet;
    for(int i = 0; i < localDataSet.size(); i++) {
        String[] localData = localDataSet.get(i).toString().split(":");
        allListMap.put(i, localData[0]);    //('순서', 'seq')
    }
}
    
@Override
public void onBindViewHolder(@NonNull ViewHolder holder, int position) {
    //checkedMap에 저장되어있는 체크유무를 판별(처음에는 체크돼있는게 없으니 모두 false)
    //스크롤을 내리고 올리면 뷰를 재사용하는 메커니즘상 기존과는 다른게 체크됨
    if(checkedMap.containsKey(position)) {  //해당되는 키가 있으면 true
        holder.dbDataListCheck.setChecked(true);
    }else {
        holder.dbDataListCheck.setChecked(false);
    }
        
    int tempPosition = position;
    //체크시 checkedMap에 저장
    holder.dbDataListCheck.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            if(holder.dbDataListCheck.isChecked()) {
                checkedMap.put(tempPosition, tempText[0]);  //('위치', 'seq')
            }else {
                checkedMap.remove(tempPosition);            //해당 위치의 Map 데이터 삭제
            }
        }
    });
}
    
//전체선택
public void setSelectAll(int mode) {
    if(mode == 0) {
        for(int i = 0; i < localDataSet.size(); i++) {
            checkedMap.put(i, allListMap.get(i));       //('순서', 'seq')
        }
    }else {
        checkedMap.clear();
    }
    notifyDataSetChanged();     //새로고침
}
``