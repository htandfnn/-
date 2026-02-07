#include<iostream>
using namespace std;
#include<string>
#define MAX 1000

struct Person
{
	string m_Name;
	int m_Sex;
	int m_Age;
	string m_Phone;
	string m_Addr;
};

struct Addressbook {
	struct Person personArray[MAX];

	int m_Size;

};

//菜单界面
void showMenu();

//添加联系人
void addPerson(struct Addressbook* abs);

//显示所有联系人
void showPerson(struct Addressbook* abs);

//按名字寻找联系人
int isExist(Addressbook* abs, string name);

//删除联系人
void deletePerson(Addressbook* abs);

//查找指定联系人信息
void findPerson(Addressbook* abs);

//修改指定联系人信息
void modifyPerson(Addressbook* abs);

//清空联系人
void cleanPerson(Addressbook* abs);

int main()
{
	Addressbook abs;

	abs.m_Size = 0;

	while (true) {
		showMenu();

		int select = 0;
		cin >> select;
		switch (select) {
		case 1:
			addPerson(&abs);
			break;
		case 2:
			showPerson(&abs);
			break;
		case 3:
			deletePerson(&abs);
			break;
		case 4:
			findPerson(&abs);
			break;
		case 5:
			modifyPerson(&abs);
			break;
		case 6:
			cleanPerson(&abs);
			break;
		case 0:
			cout << "欢迎下次使用" << endl;
			system("pause");
			return 0;
			break;
		}
	}
	system("pause");

	return 0;
}


void showMenu()
{
	cout << "1,添加联系人" << endl;
	cout << "2,显示联系人" << endl;
	cout << "3,删除联系人" << endl;
	cout << "4,查找联系人" << endl;
	cout << "5,修改联系人" << endl;
	cout << "6,清空联系人" << endl;
	cout << "0,退出通讯录" << endl;
}


void addPerson(struct Addressbook *abs) {
	if (abs->m_Size == MAX) {
		cout << "通讯录已满,无法添加！" << endl;
	}else {
		cout << "姓名：" ;
		cin >> abs->personArray[abs->m_Size].m_Name;
		cout<< "" << endl;

		cout<< "性别：\n1.男\n2.女\n" ;
		int sex = 0;
		while (true) {
			cin >> sex;
			if (sex == 1 || sex == 2) {
				abs->personArray[abs->m_Size].m_Sex = sex;
				break;
			}
			cout << "请重新输入" << endl;
		}
		cout << "" << endl;

		cout<< "年龄：" ;
		cin >> abs->personArray[abs->m_Size].m_Age;
		cout << "" << endl;

		cout<< "电话：" ;
		cin >> abs->personArray[abs->m_Size].m_Phone;
		cout << "" << endl;

		cout<< "地址：" ;
		cin >> abs->personArray[abs->m_Size].m_Addr;

		abs->m_Size++;

		cout << "添加成功" << endl;

		system("pause");
		system("cls");//清空屏幕
	}
}

void showPerson(struct Addressbook *abs) {
	if (abs->m_Size == 0) {
		cout << "当前列表为空" << endl;
	}
	else {
		for (int i = 0; i < abs->m_Size; i++) {
			cout << "姓名："<<abs->personArray[i].m_Name<<"\t";
			cout << "性别：" << (abs->personArray[i].m_Sex == 1?"男" : "女") << "\t";
			cout << "年龄："<<abs->personArray[i].m_Age << "\t";
			cout << "电话："<<abs->personArray[i].m_Phone << "\t";
			cout << "地址：" << abs->personArray[i].m_Addr << endl;
		}
	}
	system("pause");
	system("cls");
}

int isExist(Addressbook* abs, string name) {
	for (int i = 0; i < abs->m_Size; i++) {
		if (abs->personArray[i].m_Name == name) {
			return i;
		}
	}
	return -1;
}

void deletePerson(Addressbook* abs) {
	cout << "请输入您要删除的联系人的姓名" << endl;
	string name;
	cin >> name;

	int ret=isExist(abs, name);
	if (ret == -1) {
		cout << "查无此人" << endl;
		system("pause");
		system("cls");
	}
	else {
		for (int i = ret; i < abs->m_Size; i++) {
			abs->personArray[i].m_Name = abs->personArray[i + 1].m_Name;
			abs->personArray[i].m_Sex = abs->personArray[i + 1].m_Sex;
			abs->personArray[i].m_Age = abs->personArray[i + 1].m_Age;
			abs->personArray[i].m_Phone = abs->personArray[i + 1].m_Phone;
			abs->personArray[i].m_Addr = abs->personArray[i + 1].m_Addr;
		}
		abs->m_Size--;
		cout << "删除成功" << endl;
		system("pause");
		system("cls");
	}
}

void findPerson(Addressbook* abs) {
	cout << "请输入查找的联系人的姓名" << endl;
	string name;
	cin >> name;
	int ret= isExist(abs, name);
	if (ret == -1) {
		cout << "查无此人" << endl;
		system("pause");
		system("cls");
	}
	else {
		cout << "姓名：" << abs->personArray[ret].m_Name << "\t";
		cout << "性别：" << (abs->personArray[ret].m_Sex == 1 ? "男" : "女") << "\t";
		cout << "年龄：" << abs->personArray[ret].m_Age << "\t";
		cout << "电话：" << abs->personArray[ret].m_Phone << "\t";
		cout << "地址：" << abs->personArray[ret].m_Addr << endl;
		system("pause");
		system("cls");
	}
}

void modifyPerson(Addressbook* abs) {
	cout << "请输入您要修改的联系人的名字" << endl;
	string name;
	cin >> name;
	int ret = isExist(abs, name);
	if (ret == -1) {
		cout << "查无此人" << endl;
		system("pause");
		system("cls");
	}
	else {
		cout << "姓名：";
		cin >> abs->personArray[ret].m_Name;
		cout << "" << endl;

		cout << "性别：\n1.男\n2.女\n";
		int sex = 0;
		while (true) {
			cin >> sex;
			if (sex == 1 || sex == 2) {
				abs->personArray[ret].m_Sex = sex;
				break;
			}
			cout << "请重新输入" << endl;
		}
		cout << "" << endl;

		cout << "年龄：";
		cin >> abs->personArray[ret].m_Age;
		cout << "" << endl;

		cout << "电话：";
		cin >> abs->personArray[ret].m_Phone;
		cout << "" << endl;

		cout << "地址：";
		cin >> abs->personArray[ret].m_Addr;

		cout << "修改成功" << endl;

		system("pause");
		system("cls");//清空屏幕
	}
}

void cleanPerson(Addressbook* abs) {
	cout << "您确定要清空联系人？\n1.确定\n2.不确定" << endl;
	int a = 0;
	cin >> a;
	if (a == 1) {
		abs->m_Size = 0;
		cout << "联系人已清空" << endl;
		system("pause");
		system("cls");
	}
	else {
		system("pause");
		system("cls");
	}
}
