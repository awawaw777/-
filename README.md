# -
<mxfile host="app.diagrams.net" modified="2026-12-23T10:46:00.000Z" agent="Mozilla/5.0" version="24.0.0" type="device">
  <diagram id="er-snake-3x3" name="Страница-1">
    <mxGraphModel dx="1200" dy="800" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1169" pageHeight="827" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />

        <!-- РЯД 1 -->
        <mxCell id="b1" value="&lt;b&gt;Заказчики&lt;/b&gt;&lt;hr&gt;PK Заказчик_id&lt;br&gt;Наименование&lt;br&gt;ИНН, Адрес&lt;br&gt;Телефон, Тип" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="80" y="80" width="240" height="120" as="geometry" />
        </mxCell>

        <mxCell id="b2" value="&lt;b&gt;ЗаказыПокупателей&lt;/b&gt;&lt;hr&gt;PK Заказ_id&lt;br&gt;НомерЗаказа, ДатаЗаказа&lt;br&gt;FK Заказчик_id&lt;br&gt;Исполнитель" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="400" y="80" width="240" height="120" as="geometry" />
        </mxCell>

        <mxCell id="b3" value="&lt;b&gt;ПозицииЗаказов&lt;/b&gt;&lt;hr&gt;PK Позиция_id&lt;br&gt;FK Заказ_id&lt;br&gt;FK Номенклатура_id&lt;br&gt;Количество, Цена, Скидка" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="720" y="80" width="240" height="120" as="geometry" />
        </mxCell>

        <!-- РЯД 2 (справа налево) -->
        <mxCell id="b6" value="&lt;b&gt;Номенклатура&lt;/b&gt;&lt;hr&gt;PK Номенклатура_id&lt;br&gt;Код (уникальный)&lt;br&gt;Наименование&lt;br&gt;ЕдиницаИзмерения, Вид" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="720" y="280" width="240" height="120" as="geometry" />
        </mxCell>

        <mxCell id="b5" value="&lt;b&gt;ЗаказыНаПроизводство&lt;/b&gt;&lt;hr&gt;PK ЗаказПроизводства_id&lt;br&gt;НомерЗаказа, ДатаЗаказа&lt;br&gt;FK Номенклатура_id&lt;br&gt;Количество, Подразделение" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="400" y="280" width="240" height="120" as="geometry" />
        </mxCell>

        <mxCell id="b4" value="&lt;b&gt;ПотребностьВМатериалах&lt;/b&gt;&lt;hr&gt;PK Потребность_id&lt;br&gt;FK ЗаказПроизводства_id&lt;br&gt;FK Номенклатура_id (материал)&lt;br&gt;Количество" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="80" y="280" width="240" height="120" as="geometry" />
        </mxCell>

        <!-- РЯД 3 -->
        <mxCell id="b7" value="&lt;b&gt;ТехнологическиеОперацииЗаказа&lt;/b&gt;&lt;hr&gt;PK ОперацияЗаказа_id&lt;br&gt;FK ЗаказПроизводства_id&lt;br&gt;FK Номенклатура_id (операция)&lt;br&gt;Количество" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="80" y="480" width="240" height="120" as="geometry" />
        </mxCell>

        <mxCell id="b8" value="&lt;b&gt;СпецификацияМатериалов&lt;/b&gt;&lt;hr&gt;PK СпецификацияМатериалов_id&lt;br&gt;FK Номенклатура_id (изделие)&lt;br&gt;FK Материал_id&lt;br&gt;Количество" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="400" y="480" width="240" height="120" as="geometry" />
        </mxCell>

        <mxCell id="b9" value="&lt;b&gt;Цены&lt;/b&gt;&lt;hr&gt;PK Цена_id&lt;br&gt;FK Номенклатура_id (UNIQUE)&lt;br&gt;Цена" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="720" y="480" width="240" height="120" as="geometry" />
        </mxCell>

        <!-- 10-я таблица -->
        <mxCell id="b10" value="&lt;b&gt;СпецификацияОпераций&lt;/b&gt;&lt;hr&gt;PK СпецификацияОпераций_id&lt;br&gt;FK Номенклатура_id (изделие)&lt;br&gt;FK Операция_id&lt;br&gt;НормаВремени" style="rounded=0;whiteSpace=wrap;html=1;align=left;verticalAlign=top;spacingLeft=8;spacingTop=6;fillColor=#ffffff;strokeColor=#000000;fontFamily=Arial;fontSize=12;" vertex="1" parent="1">
          <mxGeometry x="400" y="650" width="240" height="110" as="geometry" />
        </mxCell>

        <!-- СТРЕЛКИ (точно как на фото) -->
        <mxCell id="e1" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;" edge="1" parent="1" source="b1" target="b2">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>

        <mxCell id="e2" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;" edge="1" parent="1" source="b2" target="b3">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>

        <mxCell id="e3" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=1;entryY=0.5;entryDx=0;entryDy=0;" edge="1" parent="1" source="b3" target="b6">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="1020" y="140" />
              <mxPoint x="1020" y="340" />
            </Array>
          </mxGeometry>
        </mxCell>

        <mxCell id="e4" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;" edge="1" parent="1" source="b6" target="b5">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>

        <mxCell id="e5" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;" edge="1" parent="1" source="b5" target="b4">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>

        <mxCell id="e6" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;" edge="1" parent="1" source="b4" target="b7">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>

        <mxCell id="e7" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;" edge="1" parent="1" source="b7" target="b8">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>

        <mxCell id="e8" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;" edge="1" parent="1" source="b9" target="b8">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>

        <mxCell id="e9" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;strokeColor=#000000;endArrow=classic;endFill=1;" edge="1" parent="1" source="b8" target="b10">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
