### 11월 17일 CoreData 학습

오늘의 주제: Core Data

학습한 내용을 정리하거나 참고자료를 올려주세요😀

- 코어 데이터 튜토리얼
    
    - [https://www.raywenderlich.com/7569-getting-started-with-core-data-tutoria](https://www.raywenderlich.com/7569-getting-started-with-core-data-tutorial)
    - [https://zeddios.tistory.com/987](https://zeddios.tistory.com/987)

- Codegen에서의 Menu는 3가지가 있다.
    - Manual/None은 Class, Extension
    - Class Definition은 Class, Extension 필요없음
    - Category/Extension은 Class만 필요

<img width="218" alt="1" src="https://user-images.githubusercontent.com/46857148/99373055-505fdd80-2904-11eb-97d2-d107d12bb83a.png">
<img width="861" alt="2" src="https://user-images.githubusercontent.com/46857148/99373065-52c23780-2904-11eb-818f-49a49b954ae0.png">

```swift
// Core Data save

// Setting
let appDelegate = UIApplication.shared.delegate as! AppDelegate
let context = appDelegate.persistentContainer.viewContext

// 저장1
let person = Person(context: context)

person.age = 1
person.name = "name"
person.person = "person"

try? context.save()

// 저장2
let entity = NSEntityDescription.entity(forEntityName: "Person", in: context)
if let entity = entity {
    let model = NSManagedObject(entity: entity, insertInto: context)
    model.setValue(123, forKey: "age")
    model.setValue("n", forKey: "name")
    model.setValue("p", forKey: "person")
}
try? context.save()
```

```swift
// 출력
func fetchContact() {
    let appDelegate = UIApplication.shared.delegate as! AppDelegate
    let context = appDelegate.persistentContainer.viewContext
    do {
        let contact = try context.fetch(Person.fetchRequest()) as! [Person]
        contact.forEach {
            print($0.name)
        }
    } catch {
        print(error.localizedDescription)
    }
}
```

```swift
// 삭제
let request2: NSFetchRequest<Person> = Person.fetchRequest()
deleteAll(request: request2)

func deleteAll<T: NSManagedObject>(request: NSFetchRequest<T>) {
    let request: NSFetchRequest<NSFetchRequestResult> = T.fetchRequest()
    let delete = NSBatchDeleteRequest(fetchRequest: request)
    try? self.context.execute(delete)
}
```

* [NSPredicate CheetSheet](https://academy.realm.io/posts/nspredicate-cheatsheet/)



