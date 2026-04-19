# [ 실습 1 ] Claude 활용

## 첫 프롬프트 입력
 
내 정보를 확인하고 GPT와 다를 점 3개를 알려줌.

<img width="743" height="566" alt="1" src="https://github.com/user-attachments/assets/a46f386f-f62d-41e0-ad16-cdb621a18c03" />
<img width="724" height="435" alt="1-1" src="https://github.com/user-attachments/assets/97f1e78e-66c7-4720-a346-9e649b999fe1" />


## week5에서 배운 원칙 점검

week5에 배웠던 것처럼 더 많은 조건과 상황을 넣을 때 더욱 양질의 정보를 제공함.

<img width="736" height="690" alt="2" src="https://github.com/user-attachments/assets/da67aca9-9f94-4a59-a0a1-a49b7e0e9193" />
<img width="728" height="660" alt="2-1" src="https://github.com/user-attachments/assets/126b7cd1-20cb-4f07-99a0-55369bb649b3" />
<img width="760" height="678" alt="3" src="https://github.com/user-attachments/assets/2f82a73a-3083-4842-b8ef-766dd9252793" />
<img width="727" height="717" alt="3-1" src="https://github.com/user-attachments/assets/53588bd6-8d2c-4a4f-964a-e7d756c64f49" />
<img width="728" height="164" alt="3-2" src="https://github.com/user-attachments/assets/4c06efd8-f939-4d6d-84e3-0149203b9190" />


# [ 실습 2 ] 긴 문서 요약하기

1900년부터 현재까지의 여성 패션변화에 분석내용을 담은 시각정보디자인때 작업한 책과 내용을 클로드에 업로드 한 후, 분석과 요약을 부탁해 보았다.

<img width="746" height="572" alt="4" src="https://github.com/user-attachments/assets/6445dc8a-5828-49af-8541-ed10964f3b56" />
<img width="741" height="615" alt="4-1" src="https://github.com/user-attachments/assets/6fdd7c71-8c34-49f8-a8c1-71b9fa11b070" />

## [ 실습 2 심화 ] 문서내 특정 정보 추출

<img width="762" height="608" alt="5" src="https://github.com/user-attachments/assets/92df2c7f-2496-4a3a-8e71-a6c6fa8225ef" />
<img width="741" height="643" alt="5-1" src="https://github.com/user-attachments/assets/7573fb56-e322-49ef-bd3d-7b7861f5f12e" />

## [ 실습 2 심화 ] 바판적 사고 훈련

<img width="756" height="613" alt="6" src="https://github.com/user-attachments/assets/154bcefb-27d9-46f8-9484-f38edb0131db" />
<img width="736" height="487" alt="6-1" src="https://github.com/user-attachments/assets/e0128b69-6523-409e-a3ca-5743056a338a" />
<img width="732" height="347" alt="6-2" src="https://github.com/user-attachments/assets/8b065b95-d84b-4ef4-b7c4-a019c4d23ce7" />

# [ 실습 3 ] 조건이 부여된 복잡한 코드 생성

<details>
<summary>여기를 클릭하여 펼치기/접기 (할 일 관리 프로그램)</summary>

### 숨겨진 내용
"""
=====================================
  할 일 관리 프로그램 (Todo Manager)
=====================================
Python으로 만든 콘솔 기반 할 일 관리 프로그램입니다.
파일에 저장/불러오기 기능이 포함되어 있습니다.
"""

import json          # 데이터를 JSON 형식으로 저장/불러오기 위해 사용
import os            # 파일 존재 여부 확인을 위해 사용
from datetime import datetime  # 날짜/시간 기록을 위해 사용

# ─────────────────────────────────────────
# 전역 설정
# ─────────────────────────────────────────
FILE_NAME = "todos.json"   # 할 일 목록을 저장할 파일 이름


# ─────────────────────────────────────────
# 파일 관련 함수
# ─────────────────────────────────────────

def load_todos():
    """
    파일에서 할 일 목록을 불러옵니다.
    
    Returns:
        list: 할 일 딕셔너리의 리스트.
              파일이 없거나 오류가 생기면 빈 리스트를 반환합니다.
    
    할 일 딕셔너리 구조:
        {
            "id"       : int  - 고유 번호 (1부터 시작)
            "title"    : str  - 할 일 내용
            "done"     : bool - 완료 여부 (False: 미완료, True: 완료)
            "created"  : str  - 추가한 날짜/시간 문자열
        }
    """
    # 저장 파일이 존재하는지 먼저 확인합니다.
    if not os.path.exists(FILE_NAME):
        return []   # 파일이 없으면 빈 목록 반환

    try:
        with open(FILE_NAME, "r", encoding="utf-8") as f:
            return json.load(f)   # JSON 파일을 파이썬 리스트로 변환
    except (json.JSONDecodeError, IOError) as e:
        # JSON 형식이 깨졌거나 파일 읽기 오류가 발생한 경우
        print(f"  ⚠️  파일을 불러오는 중 오류가 발생했습니다: {e}")
        print("  빈 목록으로 시작합니다.\n")
        return []


def save_todos(todos):
    """
    할 일 목록을 파일에 저장합니다.

    Args:
        todos (list): 저장할 할 일 딕셔너리의 리스트

    Returns:
        bool: 저장 성공이면 True, 실패하면 False
    """
    try:
        with open(FILE_NAME, "w", encoding="utf-8") as f:
            # indent=2 : 보기 좋게 들여쓰기, ensure_ascii=False : 한글 유지
            json.dump(todos, f, indent=2, ensure_ascii=False)
        return True
    except IOError as e:
        print(f"  ❌ 저장 중 오류가 발생했습니다: {e}")
        return False


# ─────────────────────────────────────────
# 핵심 기능 함수
# ─────────────────────────────────────────

def add_todo(todos):
    """
    새로운 할 일을 목록에 추가합니다.

    Args:
        todos (list): 현재 할 일 목록 (이 리스트에 직접 항목을 추가합니다)
    """
    print("\n  ── 할 일 추가 ─────────────────")
    
    # 사용자로부터 할 일 내용을 입력받습니다.
    title = input("  추가할 내용을 입력하세요: ").strip()

    # 빈 문자열(공백만 입력한 경우)은 거부합니다.
    if not title:
        print("  ⚠️  내용이 비어있습니다. 다시 시도해주세요.")
        return

    # 새 할 일 항목 딕셔너리를 만듭니다.
    new_todo = {
        # 현재 목록이 비어 있으면 1번, 아니면 마지막 id + 1
        "id"     : (todos[-1]["id"] + 1) if todos else 1,
        "title"  : title,
        "done"   : False,   # 처음엔 항상 미완료 상태
        "created": datetime.now().strftime("%Y-%m-%d %H:%M")  # 현재 시각 기록
    }

    todos.append(new_todo)   # 목록에 추가

    # 즉시 파일에 저장합니다.
    if save_todos(todos):
        print(f"  ✅ '{title}' 이(가) 추가되었습니다! (번호: {new_todo['id']})")


def show_todos(todos):
    """
    전체 할 일 목록을 출력합니다.

    Args:
        todos (list): 출력할 할 일 목록
    """
    print("\n  ── 할 일 목록 ─────────────────")

    # 목록이 완전히 비어 있는 경우
    if not todos:
        print("  📭 등록된 할 일이 없습니다.")
        return

    # 완료된 항목과 미완료 항목의 수를 계산해 요약 출력
    total    = len(todos)
    done_cnt = sum(1 for t in todos if t["done"])
    print(f"  전체 {total}개  |  완료 {done_cnt}개  |  남은 것 {total - done_cnt}개\n")

    # 각 항목을 한 줄씩 출력합니다.
    for todo in todos:
        # 완료 여부에 따라 아이콘과 스타일 결정
        if todo["done"]:
            status = "✅"
            marker = "[완료]"
        else:
            status = "⬜"
            marker = "      "   # 미완료는 [완료] 자리를 공백으로 채워 정렬

        print(f"  {status} {todo['id']:>3}. {marker} {todo['title']}")
        print(f"            추가일시: {todo['created']}")

    print()   # 목록 마지막에 빈 줄 출력


def complete_todo(todos):
    """
    특정 할 일을 완료 상태로 변경합니다.

    Args:
        todos (list): 현재 할 일 목록
    """
    print("\n  ── 완료 표시 ──────────────────")

    # 완료할 항목이 없는 경우
    if not todos:
        print("  📭 목록이 비어있습니다.")
        return

    # 목록을 먼저 보여줘서 어떤 번호를 입력할지 알게 합니다.
    show_todos(todos)

    try:
        num = int(input("  완료 처리할 번호를 입력하세요: "))
    except ValueError:
        # 숫자가 아닌 값을 입력한 경우
        print("  ⚠️  올바른 번호를 입력해주세요.")
        return

    # id가 입력한 번호와 일치하는 항목을 찾습니다.
    for todo in todos:
        if todo["id"] == num:
            if todo["done"]:
                # 이미 완료된 항목인 경우 알려줍니다.
                print(f"  ℹ️  '{todo['title']}' 은(는) 이미 완료된 항목입니다.")
            else:
                todo["done"] = True   # 완료 상태로 변경
                if save_todos(todos):
                    print(f"  ✅ '{todo['title']}' 을(를) 완료 처리했습니다!")
            return   # 항목을 찾았으므로 함수 종료

    # 반복문이 끝날 때까지 일치하는 id가 없었던 경우
    print(f"  ⚠️  번호 {num}에 해당하는 항목을 찾을 수 없습니다.")


def delete_todo(todos):
    """
    특정 할 일을 목록에서 삭제합니다.

    Args:
        todos (list): 현재 할 일 목록 (이 리스트에서 항목을 제거합니다)
    """
    print("\n  ── 할 일 삭제 ─────────────────")

    if not todos:
        print("  📭 목록이 비어있습니다.")
        return

    show_todos(todos)

    try:
        num = int(input("  삭제할 번호를 입력하세요: "))
    except ValueError:
        print("  ⚠️  올바른 번호를 입력해주세요.")
        return

    # id가 일치하는 항목을 목록에서 찾습니다.
    for todo in todos:
        if todo["id"] == num:
            # 실수로 삭제하는 것을 방지하기 위해 한 번 더 확인합니다.
            confirm = input(f"  '{todo['title']}' 을(를) 삭제하시겠습니까? (y/n): ").lower()
            if confirm == "y":
                todos.remove(todo)   # 리스트에서 해당 항목 제거
                if save_todos(todos):
                    print("  🗑️  삭제되었습니다.")
            else:
                print("  취소되었습니다.")
            return

    print(f"  ⚠️  번호 {num}에 해당하는 항목을 찾을 수 없습니다.")


# ─────────────────────────────────────────
# 메뉴 및 프로그램 진입점
# ─────────────────────────────────────────

def print_menu():
    """
    사용자에게 선택 메뉴를 출력합니다.
    """
    print("=" * 40)
    print("      📝  할 일 관리 프로그램")
    print("=" * 40)
    print("  1️⃣   할 일 추가")
    print("  2️⃣   목록 보기")
    print("  3️⃣   완료 표시")
    print("  4️⃣   삭제")
    print("  0️⃣   종료")
    print("=" * 40)


def main():
    """
    프로그램의 메인 함수입니다.
    프로그램 시작 시 파일에서 데이터를 불러오고,
    사용자의 선택에 따라 각 기능을 반복 실행합니다.
    """
    print("\n  🎉 할 일 관리 프로그램을 시작합니다!\n")

    # 프로그램 시작 시 저장된 데이터를 불러옵니다.
    todos = load_todos()

    if todos:
        print(f"  💾 저장된 할 일 {len(todos)}개를 불러왔습니다.\n")

    # 0(종료)을 선택할 때까지 메뉴를 반복해서 보여줍니다.
    while True:
        print()
        print_menu()

        choice = input("  선택하세요 (0~4): ").strip()

        # 사용자 선택에 따라 해당 함수를 호출합니다.
        if choice == "1":
            add_todo(todos)
        elif choice == "2":
            show_todos(todos)
        elif choice == "3":
            complete_todo(todos)
        elif choice == "4":
            delete_todo(todos)
        elif choice == "0":
            print("\n  👋 프로그램을 종료합니다. 수고하셨습니다!\n")
            break   # while 루프를 빠져나와 프로그램 종료
        else:
            # 0~4 이외의 값을 입력한 경우
            print("  ⚠️  0~4 사이의 번호를 입력해주세요.")


# ─────────────────────────────────────────
# 스크립트 직접 실행 시 main() 호출
# ─────────────────────────────────────────
# 이 파일을 직접 실행할 때만 main()이 호출됩니다.
# 다른 파일에서 import할 때는 호출되지 않습니다.
if __name__ == "__main__":
    main()

</details>


## [ 실습 3 심화 ] 시니어 개발자 수준의 코드 리뷰

객체지향(OOP) 리팩토리 요청

<details>
<summary>여기를 클릭하여 펼치기/접기 (실습 3 심화 코드)</summary>

"""
=====================================================
  할 일 관리 프로그램 - OOP(객체지향) 버전
=====================================================
[ 클래스 구조 ]
  ┌─────────────────────────────────────────────┐
  │  TodoItem                                   │
  │  - 할 일 '한 개'의 데이터와 동작을 담당      │
  │  - id, title, done, created 속성 보유        │
  │  - complete(), to_dict(), from_dict() 메서드 │
  └───────────────────┬─────────────────────────┘
                      │  여러 개의 TodoItem을 관리
  ┌───────────────────▼─────────────────────────┐
  │  TodoManager                                │
  │  - 할 일 '목록 전체'의 저장소 + 파일 I/O    │
  │  - add(), complete(), delete(), list 속성   │
  └───────────────────┬─────────────────────────┘
                      │  TodoManager를 사용해 UI 제공
  ┌───────────────────▼─────────────────────────┐
  │  TodoApp                                    │
  │  - 메뉴 출력, 사용자 입력 처리              │
  │  - run()으로 전체 프로그램 실행              │
  └─────────────────────────────────────────────┘
"""

import json
import os
from datetime import datetime


# ═══════════════════════════════════════════════════
# 클래스 1 : TodoItem  ─  할 일 '한 개'를 표현
# ═══════════════════════════════════════════════════
class TodoItem:
    """
    할 일 한 개(아이템)를 나타내는 클래스입니다.

    OOP 관점에서 '할 일'이라는 개념을 독립적인 객체로 분리했습니다.
    이전 버전에서는 딕셔너리로 데이터만 저장했지만,
    이제는 데이터(속성) + 행동(메서드)이 한 곳에 모여 있습니다.

    Attributes:
        id      (int)  : 고유 번호
        title   (str)  : 할 일 내용
        done    (bool) : 완료 여부
        created (str)  : 생성 일시 문자열
    """

    def __init__(self, id: int, title: str, done: bool = False, created: str = None):
        """
        TodoItem 객체를 생성합니다.

        __init__ 은 객체가 처음 만들어질 때 자동으로 호출되는
        '생성자(constructor)' 메서드입니다.
        self 는 '이 객체 자신'을 가리킵니다.

        Args:
            id      : 고유 번호 (TodoManager가 자동 부여)
            title   : 할 일 내용
            done    : 완료 여부 (기본값 False = 미완료)
            created : 생성 일시. 없으면 현재 시각을 자동으로 설정
        """
        self.id      = id
        self.title   = title
        self.done    = done
        # created가 주어지지 않으면 현재 시각을 자동으로 기록
        self.created = created or datetime.now().strftime("%Y-%m-%d %H:%M")

    # ── 행동(메서드) ─────────────────────────────────

    def complete(self):
        """
        이 할 일을 완료 상태로 변경합니다.

        OOP의 장점: '완료'라는 행동이 데이터(done) 바로 옆에 있어
        어디서 done을 바꾸는지 한눈에 파악할 수 있습니다.

        Returns:
            bool: 이미 완료였으면 False, 새로 완료 처리했으면 True
        """
        if self.done:
            return False   # 이미 완료된 상태
        self.done = True
        return True

    def to_dict(self) -> dict:
        """
        이 객체를 JSON 저장에 적합한 딕셔너리로 변환합니다.

        파일 저장 시 json.dump()는 Python 객체를 직접 받지 못하므로
        딕셔너리로 변환하는 과정이 필요합니다.

        Returns:
            dict: 속성들을 담은 딕셔너리
        """
        return {
            "id"     : self.id,
            "title"  : self.title,
            "done"   : self.done,
            "created": self.created,
        }

    @classmethod
    def from_dict(cls, data: dict) -> "TodoItem":
        """
        딕셔너리에서 TodoItem 객체를 복원합니다.

        @classmethod 란?
          일반 메서드(self)는 '이미 존재하는 객체'에서 호출합니다.
          클래스 메서드(cls)는 '클래스 자체'에서 호출하며,
          새 객체를 만들어 반환하는 '팩토리 메서드'로 자주 씁니다.
          예) TodoItem.from_dict({"id":1, "title":"공부",...})

        Args:
            data (dict): JSON 파일에서 불러온 딕셔너리

        Returns:
            TodoItem: 복원된 객체
        """
        return cls(
            id      = data["id"],
            title   = data["title"],
            done    = data["done"],
            created = data["created"],
        )

    def __str__(self) -> str:
        """
        print(todo_item) 했을 때 출력될 문자열을 정의합니다.
        (Python 특수 메서드 = 'dunder method'라고 부릅니다)
        """
        status = "✅" if self.done else "⬜"
        marker = "[완료]" if self.done else "      "
        return (
            f"  {status} {self.id:>3}. {marker} {self.title}\n"
            f"            추가일시: {self.created}"
        )


# ═══════════════════════════════════════════════════
# 클래스 2 : TodoManager  ─  목록 전체를 관리
# ═══════════════════════════════════════════════════
class TodoManager:
    """
    TodoItem 객체들의 컬렉션을 관리하고 파일 입출력을 담당합니다.

    '할 일 한 개'(TodoItem)와 '목록 전체 관리'(TodoManager)를
    분리한 것이 OOP 설계의 핵심입니다.
    각 클래스가 자기 책임만 집니다 → 단일 책임 원칙(SRP)

    Attributes:
        file_name (str)       : 저장 파일 경로
        _items    (list)      : TodoItem 객체들의 리스트 (내부 전용)
        _next_id  (int)       : 다음에 부여할 id (자동 증가)
    """

    def __init__(self, file_name: str = "todos.json"):
        """
        TodoManager를 초기화하고 파일에서 데이터를 불러옵니다.

        Args:
            file_name (str): 저장/불러오기에 사용할 파일 이름
        """
        self.file_name = file_name

        # _items : 앞에 밑줄(_)을 붙이면 '외부에서 직접 건드리지 마세요'
        #          라는 Python 관례적 표시입니다 (캡슐화)
        self._items: list[TodoItem] = []
        self._next_id: int = 1

        # 생성 즉시 파일에서 데이터 복원
        self._load()

    # ── 프로퍼티(속성처럼 쓰는 메서드) ──────────────

    @property
    def items(self) -> list[TodoItem]:
        """
        외부에서 _items를 읽을 수 있게 해주는 프로퍼티입니다.
        
        @property 란?
          메서드인데 호출할 때 ()를 쓰지 않고 속성처럼 접근합니다.
          예) manager.items  → 목록 반환
          
        _items를 직접 노출하지 않고 프로퍼티를 통해 접근하게 함으로써
        나중에 필터링, 정렬 등 추가 로직을 쉽게 끼워넣을 수 있습니다.
        """
        return self._items

    @property
    def count(self) -> int:
        """전체 할 일 개수를 반환합니다."""
        return len(self._items)

    @property
    def done_count(self) -> int:
        """완료된 할 일 개수를 반환합니다."""
        return sum(1 for item in self._items if item.done)

    # ── 핵심 기능 메서드 ─────────────────────────────

    def add(self, title: str) -> TodoItem:
        """
        새 할 일을 추가합니다.

        이전 버전의 add_todo(todos) 함수는 todos 리스트를
        인자로 받아야 했지만, OOP 버전에서는 self._items가
        항상 준비되어 있어 인자 없이 호출할 수 있습니다.

        Args:
            title (str): 할 일 내용

        Returns:
            TodoItem: 새로 생성된 할 일 객체

        Raises:
            ValueError: title이 비어있을 때
        """
        title = title.strip()
        if not title:
            raise ValueError("할 일 내용이 비어있습니다.")

        # TodoItem 객체를 생성해서 목록에 추가
        new_item = TodoItem(id=self._next_id, title=title)
        self._items.append(new_item)
        self._next_id += 1   # 다음에 부여할 id를 미리 증가
        self._save()
        return new_item

    def complete(self, item_id: int) -> TodoItem:
        """
        id로 할 일을 찾아 완료 처리합니다.

        Args:
            item_id (int): 완료 처리할 할 일의 id

        Returns:
            TodoItem: 완료 처리된 할 일 객체

        Raises:
            KeyError   : 해당 id의 항목이 없을 때
            RuntimeError: 이미 완료된 항목일 때
        """
        item = self._find_by_id(item_id)   # 내부 헬퍼 메서드로 탐색

        # TodoItem.complete() 메서드를 호출해 상태 변경
        if not item.complete():
            raise RuntimeError(f"'{item.title}' 은(는) 이미 완료된 항목입니다.")

        self._save()
        return item

    def delete(self, item_id: int) -> TodoItem:
        """
        id로 할 일을 찾아 삭제합니다.

        Args:
            item_id (int): 삭제할 할 일의 id

        Returns:
            TodoItem: 삭제된 할 일 객체 (삭제 확인 메시지 출력용)

        Raises:
            KeyError: 해당 id의 항목이 없을 때
        """
        item = self._find_by_id(item_id)
        self._items.remove(item)
        self._save()
        return item

    # ── 내부 헬퍼 메서드 (private) ───────────────────

    def _find_by_id(self, item_id: int) -> TodoItem:
        """
        id로 TodoItem을 찾아 반환합니다.
        앞에 _ 붙여서 '내부 전용'임을 표시합니다.

        이 로직이 complete()와 delete()에 중복으로 들어가면
        나중에 변경할 때 두 곳을 다 고쳐야 합니다.
        메서드로 분리하면 한 곳만 수정하면 됩니다 → DRY 원칙

        Raises:
            KeyError: 항목을 찾지 못했을 때
        """
        for item in self._items:
            if item.id == item_id:
                return item
        raise KeyError(f"번호 {item_id}에 해당하는 항목이 없습니다.")

    def _save(self):
        """
        현재 _items 목록 전체를 파일에 저장합니다.
        내부에서만 호출하는 메서드이므로 _ 붙임.
        """
        try:
            data = [item.to_dict() for item in self._items]   # 객체 → 딕셔너리 변환
            with open(self.file_name, "w", encoding="utf-8") as f:
                json.dump(data, f, indent=2, ensure_ascii=False)
        except IOError as e:
            print(f"  ❌ 저장 중 오류가 발생했습니다: {e}")

    def _load(self):
        """
        파일에서 할 일 목록을 불러와 _items를 복원합니다.
        __init__ 에서만 호출합니다.
        """
        if not os.path.exists(self.file_name):
            return   # 파일 없으면 빈 목록으로 시작

        try:
            with open(self.file_name, "r", encoding="utf-8") as f:
                data_list = json.load(f)

            # 딕셔너리 → TodoItem 객체로 복원 (from_dict 클래스 메서드 사용)
            self._items = [TodoItem.from_dict(d) for d in data_list]

            # 저장된 id 중 가장 큰 값 + 1을 다음 id로 설정
            if self._items:
                self._next_id = max(item.id for item in self._items) + 1

        except (json.JSONDecodeError, IOError, KeyError) as e:
            print(f"  ⚠️  파일 불러오기 오류: {e}  →  빈 목록으로 시작합니다.")
            self._items  = []
            self._next_id = 1


# ═══════════════════════════════════════════════════
# 클래스 3 : TodoApp  ─  UI / 사용자 상호작용 담당
# ═══════════════════════════════════════════════════
class TodoApp:
    """
    사용자와의 상호작용(메뉴 출력, 입력 처리)을 담당하는 클래스입니다.

    UI 로직(TodoApp)과 데이터 로직(TodoManager)을 분리했기 때문에
    나중에 웹 UI나 GUI로 바꾸더라도 TodoManager는 그대로 쓸 수 있습니다.
    → 이것이 OOP의 '관심사 분리(Separation of Concerns)'입니다.

    Attributes:
        manager (TodoManager): 데이터 처리를 위임할 매니저 객체
    """

    def __init__(self, file_name: str = "todos.json"):
        """
        TodoApp을 초기화합니다.
        내부에서 TodoManager를 생성해 데이터 처리를 위임합니다.
        이런 관계를 '컴포지션(Composition)' 이라고 합니다.
        """
        self.manager = TodoManager(file_name)

    # ── 메뉴 / 진입점 ────────────────────────────────

    def run(self):
        """
        프로그램을 시작하고 종료할 때까지 메인 루프를 실행합니다.
        이전의 main() 함수 역할을 메서드로 캡슐화한 것입니다.
        """
        print("\n  🎉 할 일 관리 프로그램을 시작합니다! (OOP 버전)\n")

        if self.manager.count > 0:
            print(f"  💾 저장된 할 일 {self.manager.count}개를 불러왔습니다.\n")

        # 액션 맵 : 선택지 → 메서드를 딕셔너리로 연결
        # 이렇게 하면 if/elif 가 길게 늘어나지 않습니다.
        actions = {
            "1": self._handle_add,
            "2": self._handle_show,
            "3": self._handle_complete,
            "4": self._handle_delete,
        }

        while True:
            print()
            self._print_menu()
            choice = input("  선택하세요 (0~4): ").strip()

            if choice == "0":
                print("\n  👋 프로그램을 종료합니다. 수고하셨습니다!\n")
                break

            action = actions.get(choice)   # 딕셔너리에서 메서드 꺼내기
            if action:
                action()   # 해당 핸들러 메서드 호출
            else:
                print("  ⚠️  0~4 사이의 번호를 입력해주세요.")

    @staticmethod
    def _print_menu():
        """
        메뉴를 출력합니다.

        @staticmethod 란?
          self나 cls 없이 클래스 안에 두는 '그냥 함수'입니다.
          클래스의 속성/상태에 접근할 필요가 없지만,
          논리적으로 이 클래스에 속하는 함수일 때 사용합니다.
        """
        print("=" * 40)
        print("      📝  할 일 관리 프로그램")
        print("=" * 40)
        print("  1️⃣   할 일 추가")
        print("  2️⃣   목록 보기")
        print("  3️⃣   완료 표시")
        print("  4️⃣   삭제")
        print("  0️⃣   종료")
        print("=" * 40)

    # ── 각 기능별 핸들러 ─────────────────────────────

    def _handle_add(self):
        """할 일 추가 화면을 처리합니다."""
        print("\n  ── 할 일 추가 ─────────────────")
        title = input("  추가할 내용을 입력하세요: ")

        try:
            # 실제 데이터 처리는 manager에게 위임
            new_item = self.manager.add(title)
            print(f"  ✅ '{new_item.title}' 이(가) 추가되었습니다! (번호: {new_item.id})")
        except ValueError as e:
            # manager.add()에서 발생한 예외를 여기서 잡아 사용자에게 안내
            print(f"  ⚠️  {e}")

    def _handle_show(self):
        """할 일 목록 출력을 처리합니다."""
        print("\n  ── 할 일 목록 ─────────────────")

        if self.manager.count == 0:
            print("  📭 등록된 할 일이 없습니다.")
            return

        total    = self.manager.count
        done_cnt = self.manager.done_count
        print(f"  전체 {total}개  |  완료 {done_cnt}개  |  남은 것 {total - done_cnt}개\n")

        # 각 TodoItem의 __str__ 메서드가 자동으로 호출됩니다.
        for item in self.manager.items:
            print(item)

        print()

    def _handle_complete(self):
        """완료 처리 화면을 처리합니다."""
        print("\n  ── 완료 표시 ──────────────────")

        if self.manager.count == 0:
            print("  📭 목록이 비어있습니다.")
            return

        self._handle_show()

        try:
            num  = int(input("  완료 처리할 번호를 입력하세요: "))
            item = self.manager.complete(num)
            print(f"  ✅ '{item.title}' 을(를) 완료 처리했습니다!")
        except ValueError:
            print("  ⚠️  올바른 숫자를 입력해주세요.")
        except (KeyError, RuntimeError) as e:
            # 없는 id 또는 이미 완료 상태일 때 manager가 발생시킨 예외
            print(f"  ⚠️  {e}")

    def _handle_delete(self):
        """삭제 화면을 처리합니다."""
        print("\n  ── 할 일 삭제 ─────────────────")

        if self.manager.count == 0:
            print("  📭 목록이 비어있습니다.")
            return

        self._handle_show()

        try:
            num     = int(input("  삭제할 번호를 입력하세요: "))
            # manager에서 미리 찾아 제목을 확인 (삭제 전 확인용)
            # _find_by_id는 내부 메서드지만 여기서도 예외 처리용으로 활용
            confirm = input(
                f"  번호 {num}번 항목을 삭제하시겠습니까? (y/n): "
            ).lower()

            if confirm == "y":
                item = self.manager.delete(num)
                print(f"  🗑️  '{item.title}' 이(가) 삭제되었습니다.")
            else:
                print("  취소되었습니다.")
        except ValueError:
            print("  ⚠️  올바른 숫자를 입력해주세요.")
        except KeyError as e:
            print(f"  ⚠️  {e}")


# ═══════════════════════════════════════════════════
# 프로그램 진입점
# ═══════════════════════════════════════════════════
if __name__ == "__main__":
    # TodoApp 객체를 '하나' 만들어 run() 호출.
    # 이렇게 하면 필요하면 파일 이름을 바꿔서 여러 앱을 동시에 실행할 수도 있습니다.
    app = TodoApp(file_name="todos.json")
    app.run()

</details>

<img width="768" height="719" alt="7" src="https://github.com/user-attachments/assets/ecbc4e0d-3e1a-4775-93ff-0f1fa61eb646" />
<img width="739" height="690" alt="7-1" src="https://github.com/user-attachments/assets/d682e111-dac4-4998-b703-28cda40074ce" />
<img width="728" height="443" alt="7-2" src="https://github.com/user-attachments/assets/c704dd7d-ca76-4c07-a55c-31fedeafe5cc" />

## [ 실습 3 심화 ]내 코드 분석받기

<img width="751" height="527" alt="8" src="https://github.com/user-attachments/assets/c539e2e9-f8fc-44fd-9ea4-2de137929870" />
<img width="680" height="664" alt="8-1" src="https://github.com/user-attachments/assets/1f15bb19-eab5-4aa0-bb1d-5d089c47a595" />
<img width="673" height="496" alt="8-2" src="https://github.com/user-attachments/assets/cc09a97f-fe38-4207-b446-849c8ca013e1" />
<img width="674" height="577" alt="8-3" src="https://github.com/user-attachments/assets/205e6dbc-df0e-439d-8cd5-d7b2331d5bb3" />
<img width="667" height="335" alt="8-4" src="https://github.com/user-attachments/assets/386ef22e-2979-4607-a748-9e5fd7e2bf53" />
<img width="661" height="613" alt="8-5" src="https://github.com/user-attachments/assets/424ced8a-9211-49af-a03e-ec808145c906" />


