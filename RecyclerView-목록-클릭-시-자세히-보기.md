## 설명
타이머 작동 중 지난 기록을 볼 수 있도록 DBManagePopup으로 가는 버튼을 배치했다. 그리고 더 자세한 기록을 볼 수 있게 목록을 클릭하면 자세한 내용을 Dialog로 띄우도록 했다. RecyclerView를 만드는 Adapter에 onItemClickListener이라는 인터페이스와 그 안에 onClick이라는 메서드를 선언해서 Adapter 밖에서 클릭 시 데이터를 가져올 수 있게 했다.

## DBListAdapter
``` java
interface OnItemClickListener {
        void onClick(Exercise target, int position);
    }

    private OnItemClickListener itemClickListener;

public void setItemClickListener(OnItemClickListener onItemClickListener) {
        this.itemClickListener = onItemClickListener;
    }

@Override
    public void onBindViewHolder(@NonNull ViewHolder holder, int position) {
holder.itemView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                itemClickListener.onClick(localDataSet.get(tempPosition), tempPosition);
            }
        });
}
```

## DBManagePopup
``` java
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