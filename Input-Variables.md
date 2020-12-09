1. Creating variables
2. Assigning variables
3. Reading variables

## Creating Variables:

- Define `*.tf` in the same dir.
- Create `variable` block inside of this file. 
- Provide a default if you wish to make it optional variable.

## Assigning variables:

- `terraform apply var 'varname=value'`
- Terraform automatically loads all files in the current directory with the exact name of `terraform.tfvars`
 or any variation of `*.auto.tfvars`. If the file is named something else, you can use the `-var-file` flag to specify a file name.
  
  PS: We don't recommend saving usernames and passwords to version control. You can create a local file with a name like `secret.tfvars` and use `-var-file` flag to load it. 
- Terraform will read environment variables in the form of TF_VAR_name to find the value for a variable. 
- If you execute terraform apply with any variable unspecified, Terraform will ask you to input the values interactively. 
- If no value is assigned to a variable via any of these methods and the variable has a default key in its declaration, that value will be used for the variable.

## Reading variables

- Read variables as `var.varName` in your configuration file.


## Data type

- Map data type
```
variable "amis" {
  type = "map"
  default = {
    "us-east-1" = "ami-b374d5a5"
    "us-west-2" = "ami-fc0b939c"
  }
}

//accessed as
resource "aws_instance" "example" {
  ami           = var.amis[var.region].    //The square-bracket index notation 
  instance_type = "t2.micro"
}
```

