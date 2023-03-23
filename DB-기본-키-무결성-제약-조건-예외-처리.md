## 설명
DB만 쓴다면 auto increment로 Seq를 관리하겠으나, <br/>
ArrayList도 같이 관리하기 위해서 수동으로 Seq를 관리해야 했는데 **예기치 못한 종료**(배터리 부족, 파손 등등)로 인해 마지막 Seq가 저장되지 못할 경우 무결성 제약 조건을 위배하기에 예외 처리로 문제 해결을 했다.

## TimerMenu
``` java
private void checkException(String date, String type, String name, String volume, String number) {
    DBHelper helper = new DBHelper(getActivity(), "record.db", null, 1);
    try {
        if (helper.dataInsert(MainActivity.seq, date, type, name, setNum, volume, number)) {
            MainActivity.exerciseDAO.insertObj(MainActivity.seq,
                                               date,
                                               type,
                                               name,
                                               setNum,
                                               volume,
                                               number);
            MainActivity.seq++;

            makeToast(selectName + " (으)로 기록되었습니다.");

            setNum = 0;
            setSetNum(setNum);
        }
    }catch (SQLiteConstraintException uniqueE) {
        MainActivity.seq = MainActivity.lastSeq + 1;    //마지막 기록의 seq를 가져와서 +1
        //다른 Exception이 있는 지 확인을 위한 재귀함수
        tInsertSeq(date, type, name, volume, number);
    }catch (Exception e) {
        e.printStackTrace();
        makeToast("예기치 못한 오류입니다");
    }
    helper.close();
}
``