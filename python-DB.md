```
def getConnect():
    # 打开数据库连接
    global  db,cursor

    if db == "":
        db = pymysql.connect(host=host, port=port, user=user, passwd=password, db=dbname,charset="utf8")
        cursor = db.cursor()

    return  cursor


def getOneRow(q):
    cursor  = getConnect()
    cursor.execute(q)
    results = cursor.fetchone()
    return  results

def getMutiRows(q):
    cursor = getConnect()
    cursor.execute(q)
    results = cursor.fetchall()
    return results


def closeDB():
    db.close()
```