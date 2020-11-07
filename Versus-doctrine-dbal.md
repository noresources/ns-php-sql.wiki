ns-php-sql versus Doctrine DBAL
=====================

# In short

use Doctrine :) 

Doctrine is stable, well documented and feature rich.

# Comparisons

## General

This project attempts to generate the most accurate SQL dialect 
for the targeted DBMS while Doctrine DBAL delegate this task to higher level modules
such as Doctrine ORM.

Doctrine Platform interface contains a very huge number of functions, one for each thing
thant may differ from one DBMS/Driver to another. This project attempts to keep a cleaner 
and smaller set of functions. 

## Column options

As in Doctrine, a column is an abstracted table column description

<table>
	<thead>
		<tr>
			<th></th>
			<th>Doctrine</th>
			<th>ns-phpsql</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>NOT NULL column constraint</td>	
			<td>"notnull" option</td>
			<td>COLUMN_DATA_TYPE property does not include DATA_TYPE_NULL flag</td>	
		</tr>
		<tr>
			<td>Maximum number of characters</td>	
			<td>"length" option</td>	
			<td>COLUMN_LENGTH property</td>	
		</tr>
		<tr>
			<td>Fixed size / padded content</td>	
			<td>"fixed"</td>	
			<td>COLUMN_PADDING* properties</td>	
		</tr>
		<tr>
			<td>Total number of digits</td>	
			<td>"precision" column option</td>	
			<td>COLUMN_LENGTH property</td>	
		</tr>
		<tr>
			<td>Fraction scale</td>	
			<td>"scale" column option</td>	
			<td>COLUMN_FRACTION_SCALE property</td>	
		</tr>
		<tr>
			<td>Unsigned number</td>	
			<td>"unsigned" option</td>	
			<td>COLUMN_FLAG_UNSIGNED flag of the COLUMN_FLAGS property</td>	
		</tr>
		<tr>
			<td></td>	
			<td>"comment" option</td>
			<td></td>	
		</tr>
	</tbody>
</table>