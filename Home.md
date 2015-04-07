Building a Module

https://www.odoo.com/documentation/8.0/howtos/backend.html
1.	ejecutar start.bat

    C:\Users\cmejuto\Documents\DAM\DAM_C\ServXestEmp\Tema2\GreenOdoo80win32\GreenOdoo-8.0-win32

2.	http://localhost:8069/

3.	Puestos en esta carpeta

 

Ejecutamos un terminal y el siguiente commando
 
Según el manual

    $ odoo.py scaffold <module name> <where to put it>

Esto nos creará la carpeta openacademy y el módulo.

Edito los siguientes archivos de my-modules/openacademy tal como indica el tutorial:
\__openerp__.py
\__init__.py
Controllers.py
Demo.xml
Models.py
Ir.model.access.csv
Templates.xml
Recargo los módulos e instalo el módulo openacademy
Voy a http://localhost:8069/openacademy/openacademy/

**Composition of a module**

Un modulo tiene:
•	Business objects
•	Data files
•	Web controllers

Seguimos los pasos del tutorial
Data files
El fichero demo.xml queda así:

    <openerp>
        <data>
            <record model="openacademy.course" id="course0">
                <field name="name">Course 0</field>
                <field name="description">Course 0's description</field>
            </record>
            <record model="openacademy.course" id="course1">
                <field name="name">Course 1</field>
            </record>
            <record model="openacademy.course" id="course2">
                <field name="name">Course 2</field>
                <field name="description">Course 2's description</field>
            </record>
        </data>
    </openerp>


**Actions and Menus**

OJO!!!! El tutorial dice
Danger
The action must be declared before its corresponding menu in the XML file.
Data files are executed sequentially, the action’s id must be present in the database before the menu can be created.
Tenemos que crear  la carpta views y el archivo xml openacademy openacademy/views/openacademy.xml
En \__openerp__.py añadimos la siguiente línea (en rojo)

    'data': [
        # 'security/ir.model.access.csv',
        'templates.xml',
        'views/openacademy.xml',
    ],
    # only loaded in demonstration mode
    'demo': [



**Basic views**
Views / Openacademy.xml queda así

    <?xml version="1.0" encoding="UTF-8"?>
    <openerp>
        <data>
    		 <record model="ir.ui.view" id="course_form_view">
                <field name="name">course.form</field>
                <field name="model">openacademy.course</field>
                <field name="arch" type="xml">
                    <form string="Course Form">
                        <sheet>
    						<group>
                                <field name="name"/>
                            </group>
                            <notebook>
                                <page string="Description">
                                    <field name="description"/>
                                </page>
                                <page string="About">This is an example of notebooks</page>
                            </notebook>
    
                        </sheet>
                    </form>
                </field>
            </record>
    
            <!-- window action -->
            <!--
                The following tag is an action definition for a "window action",
                that is an action opening a view or a set of views
            -->
            <record model="ir.actions.act_window" id="course_list_action">
                <field name="name">Courses</field>
                <field name="res_model">openacademy.course</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form</field>
                <field name="help" type="html">
                    <p class="oe_view_nocontent_create">Create the first course</p>
                </field>
            </record>
    
            <!-- top level menu: no parent -->
            <menuitem id="main_openacademy_menu" name="Open Academy"/>
            <!-- A first level in the left side menu is needed
                 before using action= attribute -->
            <menuitem id="openacademy_menu" name="Open Academy" parent="main_openacademy_menu"/>
            <!-- the following menuitem should appear *after*
                 its parent openacademy_menu and *after* its
                 action course_list_action -->
            <menuitem id="courses_menu" name="Courses" parent="openacademy_menu" action="course_list_action"/>
            <!-- Full id location:
                 action="openacademy.course_list_action"
                 It is not required when it is the same module -->
        </data>
    </openerp>

Search views

Añadimos el siguiente código a views/openacademy.xml

    <?xml version="1.0" encoding="UTF-8"?>
    <openerp>
        <data>
    		 <record model="ir.ui.view" id="course_form_view">
                <field name="name">course.form</field>
                <field name="model">openacademy.course</field>
                <field name="arch" type="xml">
                    <form string="Course Form">
                        <sheet>
    						<group>
                                <field name="name"/>
                            </group>
                            <notebook>
                                <page string="Description">
                                    <field name="description"/>
                                </page>
                                <page string="About">This is an example of notebooks</page>
                            </notebook>
    
                        </sheet>
                    </form>
                </field>
            </record>
    		
    <record model="ir.ui.view" id="course_search_view">
                <field name="name">course.search</field>
                <field name="model">openacademy.course</field>
                <field name="arch" type="xml">
                    <search>
                        <field name="name"/>
                        <field name="description"/>
                    </search>
                </field>
     </record>
    
            <!-- window action -->
            <!--
                The following tag is an action definition for a "window action",
                that is an action opening a view or a set of views
            -->
            <record model="ir.actions.act_window" id="course_list_action">
                <field name="name">Courses</field>
                <field name="res_model">openacademy.course</field>
                <field name="view_type">form</field>
                <field name="view_mode">tree,form</field>
                <field name="help" type="html">
                    <p class="oe_view_nocontent_create">Create the first course</p>
                </field>
            </record>
    
            <!-- top level menu: no parent -->
            <menuitem id="main_openacademy_menu" name="Open Academy"/>
            <!-- A first level in the left side menu is needed
                 before using action= attribute -->
            <menuitem id="openacademy_menu" name="Open Academy" parent="main_openacademy_menu"/>
            <!-- the following menuitem should appear *after*
                 its parent openacademy_menu and *after* its
                 action course_list_action -->
            <menuitem id="courses_menu" name="Courses" parent="openacademy_menu" action="course_list_action"/>
            <!-- Full id location:
                 action="openacademy.course_list_action"
                 It is not required when it is the same module -->
        </data>
    </openerp>


SI HAY ERRORES
Comprobar el log de errores
Openerp-server.log

**Relations between models**

Using a many2one, modify the Course and Session models to reflect their relation with other models:
•	A course has a responsible user; the value of that field is a record of the built-in model res.users.
•	A session has an instructor; the value of that field is a record of the built-in model res.partner.
•	A session is related to a course; the value of that field is a record of the model openacademy.course and is required.
•	Adapt the views.
Nota: .users son como tablas de odoo


**Inheritance**
(herencia)

Es similar a java

Añadimos el campo partner (partner.xml)
Añadimos el campo instructor como falso en todos los partners.

**Computed fields and default values**

En las vistas de cursos recogemos datos de la bd para presentarlos en la vista pero otros campos son calculados en tiempo real o tienen valor por defecto (asientos)
El computed field es por ejemplo el % de asientos ocupados

**Onchange**

Evento que se lanza cuando hay un cambio en los datos del formulario

Ejemplo
Comprueba número de asientos

**Model constraints**

Restricciones

En los ejemplos lo hace con :
@apiconstraint
 

**Advanced Views**

Crea las vistas avanzadas de cada sesión

**Workflows**
Define el estado de la sesión cuando se crea
Add a state field to the Session model. It will be used to define a workflow-ish.
A sesion can have three possible states: Draft (default), Confirmed and Done.
In the session form, add a (read-only) field to visualize the state, and buttons to change it. The valid transitions are:
•	Draft -> Confirmed
•	Confirmed -> Draft
•	Confirmed -> Done
•	Done -> Draft
1.	Add a new state field
2.	Add state-transitioning methods, those can be called from view buttons to change the record’s state
3.	And add the relevant buttons to the session’s form view

Si clicamos confirmado pasa a estado confirm. 
En estado confirmado pasa a  done

 **Security**

Limita el acceso a usuarios. 

Mecanismos de control de acceso basado en Grupo

Los grupos se crean como registros normales en el modelo res.group y se conceden acceos a través del menú. Sin embargo, incluso sin un menú, objetos todavía pueden ser accesibles indirectamente, por lo que los permisos de nivel de objeto real (leer, escribir, crear, desvincular) debe definirse para cada grupo. Por lo general, se insertan a través de archivos CSV dentro de módulos. También es posible restringir el acceso a campos específicos en una visión o un objeto utilizando el atributo grupos del campo.
derechos de acceso

Los derechos de acceso se definen como los registros del modelo ir.model.access. Cada derecho de acceso está asociado a un modelo, un grupo (o hay un grupo para el acceso global), y un conjunto de permisos: leer, escribir, crear, desvincular. Estos derechos de acceso suelen ser creados por un archivo CSV nombre de su modelo: ir.model.access.csv.
