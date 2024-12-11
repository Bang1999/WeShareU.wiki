## DTO 어노테이션
- @NoArgsConstructor
- @AllArgsConstructor
- @Getter
- @Setter

예시
```
@NoArgsConstructor
@AllArgsConstructor
@Getter
@Setter
public class SampleDTO {
    private String id;
    private String name;
    private Integer num;
    private Timestamp createdAt;
    private Timestamp updatedAt;
    private Timestamp deletedAt;
    private Boolean active;
}
```