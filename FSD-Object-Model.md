FSD's object model is really simple, every thing is a **Span**

```VB
Public Class Span
  Public ReadOnly Property fs As String
  Public ReadOnly Property bx As Integer  ' Starting Index
  Public ReadOnly Property ex As Integer  ' Finishing Index
  Public ReadOnly Property Kind As SpanKind
  Public ReadOnly Property Contents As New LinkedList(Of Span)
End Class
```