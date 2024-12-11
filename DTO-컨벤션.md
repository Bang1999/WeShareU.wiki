## DTO 어노테이션

@Noarg

@Allarg

@Getter

@Setter

@Tostring

Entity 어노테이션

Entity

Table()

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