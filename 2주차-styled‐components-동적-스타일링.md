<br>

# 개요

피드 페이지에 사용될 버튼을 만들다보니 선택 여부에 따라 버튼의 색상을 다르게 할 필요가 생겼다.

컴포넌트를 분리하는 것도 생각해봤지만 변경되는 것에 비해 너무 비효율적인 작업인 것 같아서 styled-components를 믿어보기로 했다.

<br>

# 기본 개념

styled-components는 스타일이 적용된 "**컴포넌트를 생성**"한다.

따라서 여타 컴포넌트와 마찬가지로 props로 전달받은 값을 활용할 수 있다.

<br>

## 함수 인터폴레이션 (function interpolation)

styled-components에서 CSS 속성을 설정할 때 JS 함수를 사용하여 동적으로 값을 계산하고 적용하는 것을 함수 인터폴레이션이라고 한다.

styled-components는 CSS-in-JS 라이브러리로, JS 템플릿 리터럴을 활용하여 스타일을 정의하기 때문에

함수 호출 시 해당 함수의 인수로 전달된 값들을 활용하여 동적으로 스타일을 생성할 수 있다.

<br>

## props 기반과 state 기반의 활용

보통의 경우 props 또는 state를 styled props로 전달하여 활용하게 될 것이다.

둘 사이에는 어떤 차이가 있을까?

<br>

props는 컴포넌트 외부로부터 전달된 값에 의존적이고 state는 컴포넌트 내부의 상태 변화에 따라 값이 변경된다.

따라서 값의 변화가 어디서 발생하냐에 따라 적합한 상황이 각각 다를 수 밖에 없다.

- props 기반 동적 스타일링
    
    상위 컴포넌트에서 전달된 데이터를 기반으로 스타일링.
    
    여러 타입의 컴포넌트를 렌더링해야 할 때 유용.
    
    스타일링 로직의 재사용성이 중요할 때 적합.
    
<br>

- state 기반 동적 스타일링
    
    컴포넌트 내부의 상태 변화에 따라 스타일링.
    
    사용자 상호작용에 따라 스타일이 변경되어야 할 때 유용.
    
    스타일링 로직이 컴포넌트 내부에서 결정될 때 적합.

<br>

# 적용

필드의 선택 여부에 따라 값이 변경될 `selected` state를 기반으로 색상을 변경하도록 했다.
``` javascript
const StyledField = styled.div`
  padding: 0.3rem 0.35rem 0.25rem 0.35rem;
  border: ${(props) =>
    props.$selected ? '0.08rem solid transparent' : '0.08rem solid #2fa7ff'};
  border-radius: 0.3rem;
  color: ${(props) => (props.$selected ? 'white' : '#2fa7ff')};
  background-color: ${(props) => (props.$selected ? '#2fa7ff' : 'white')};
  (중략)
`

function SelectionField({ text = '도쿄' }) {
  const [selected, setSelected] = useState(false)
  const handleSelect = useCallback(() => {
    setSelected((current) => !current)
  }, [])

  return (
    <StyledField
      onClick={selected ? null : handleSelect}
      $selected={selected}
    >
      <span>{text}</span>
      {selected ? (
        <CloseIcon
          size="0.8rem"
          onClick={handleSelect}
        />
      ) : null}
    </StyledField>
  )
}
```

<br>

함수를 분리하는 것도 역시 가능하다.
``` javascript
const getBackgroundColor = (props) => {
  if (props.$selected) return '#2fa7ff'
  return 'white'
}

const StyledButton = styled.button`
  background-color: ${getBackgroundColor};
  (중략)
`
```

<br>

상위 컴포넌트와 관계없이 상호작용에 따라 스타일이 변경될 것이기 때문에 state 기반의 동적 스타일을 적용하였다.

하지만 스타일에 props로 전달한다는 점은 props 기반이든 state 기반이든 동일하므로 스타일 내부에서 작성되는 내용과 문법은 다를 것이 없다.

다만, 상황에 따라 컴포넌트에서 해당 변수를 props로 받을지 state로 관리할 지만 결정하면 되겠다.