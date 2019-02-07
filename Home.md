# Welcome to the ComputePie wiki!
> Test
***
	
	
```css {.line-numbers}
#button {
    border: none;
}
```

😄

```c# {.line-numbers}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Data;
using SitefinityWebApp.Custom.Data;
using DataTablePager.Core;

namespace FireConference.Code.Model
{

    public class Class
    {
        protected int _ClassID;
        protected string _ClassName;
        protected string _Abbrev;
        protected string _ClassDesc;
        protected int _ClassHours;
        protected int _ClassLimit;
        protected int _InstructorLimit;
        protected bool _RequireLiveFire;
        protected string _ClassNotes;

        #region Public Properties
        public int ClassID
        {
            get { return _ClassID; }
            set { _ClassID = value; }
        }

        public string ClassName
        {
            get { return _ClassName; }
            set { _ClassName = value; }
        }

        public string Abbrev
        {
            get { return _Abbrev; }
            set { _Abbrev = value; }
        }

        public string ClassDesc
        {
            get { return _ClassDesc; }
            set { _ClassDesc = value; }
        }

        public int ClassHours
        {
            get { return _ClassHours; }
            set { _ClassHours = value; }
        }

        public int ClassLimit
        {
            get { return _ClassLimit; }
            set { _ClassLimit = value; }
        }

        public int InstructorLimit
        {
            get { return _InstructorLimit; }
            set { _InstructorLimit = value; }
        }
        public bool RequireLiveFire
        {
            get { return _RequireLiveFire; }
            set { _RequireLiveFire = value; }
        }

        public string ClassNotes
        {
            get { return _ClassNotes; }
            set { _ClassNotes = value; }
        }
        public int value
        {
            get { return _ClassID; }
            set { _ClassID = value; }
        }

        public string label
        {
            get { return _ClassName; }
            set { _ClassName = value; }
        }

        #endregion
      
        #region Constructors

        public Class()
        {
        }

        public Class(int id)
        {
            // load up the details for this Class id
            SqlParameterHelper sph = new SqlParameterHelper(ConnectionString.GetReadConnectionString(), "GetClass", 1);
            //SqlParameterHelper sph = new SqlParameterHelper(FireConferenceConfig.ConnectionString, "GetClass", 1);
            sph.DefineSqlParameter("@classId", SqlDbType.Int, ParameterDirection.Input, id);
            using (IDataReader reader = sph.ExecuteReader())
            {
                if (reader.Read())
                {
                    this.LoadFromReader(reader);
                }
                else
                {
                    if (!reader.IsClosed) reader.Close();
                    throw new ApplicationException("Class does not exist.");
                }
            }
        }

        public Class(IDataReader reader)
        {
            this.LoadFromReader(reader);
        }

        public static Class GetClass(int id)
        {
            return new Class(id);
        }

        #endregion

        #region Static methods
        // static method to get all Classes
        public static List<Class> GetClasses()
        {
            // we have a special routine in the sqlhelper that serializes a table to a strongly typed class
            string con = ConnectionString.GetReadConnectionString();
            return SqlHelper.ExecuteSPToSTCollection<Class>(ConnectionString.GetReadConnectionString(), "GetClasses", null).ToList();
        }


        public static List<Class> GetClassByUserID(int userid)
        {
            // we have a special routine in the sqlhelper that serializes a table to a strongly typed class
            return SqlHelper.ExecuteSPToSTCollection<Class>(ConnectionString.GetReadConnectionString(), "GetClassByUserId", new { UserID = userid }).ToList();
        }
        #endregion

        #region Private Methods

        protected void LoadFromReader(IDataReader reader)
        {
            if (reader != null && !reader.IsClosed)
            {
                _ClassID = Convert.ToInt32(reader["ClassID"].ToString());
                _ClassName = reader["ClassName"].ToString();
                _Abbrev = reader["Abbrev"].ToString();
                _ClassDesc = reader["ClassDesc"].ToString();
                _ClassNotes = reader["ClassNotes"].ToString();
            }
        }
        #endregion

        #region Public CRUD Methods
        public List<FieldError> UpdateClass(int loginuserid)
        {
            List<FieldError> retVal = null;

            // set up connection and parameters for db update
            SqlParameterHelper sph = new SqlParameterHelper(ConnectionString.GetWriteConnectionString(), "UpdateClass", 10);
            sph.DefineSqlParameter("@classId", SqlDbType.Int, ParameterDirection.Input,_ClassID);
            sph.DefineSqlParameter("@className", SqlDbType.VarChar, ParameterDirection.Input, _ClassName);
            sph.DefineSqlParameter("@abbrev", SqlDbType.VarChar, ParameterDirection.Input, _Abbrev);
            sph.DefineSqlParameter("@ClassDesc", SqlDbType.VarChar, ParameterDirection.Input, _ClassDesc);
            sph.DefineSqlParameter("@classhours", SqlDbType.Int, ParameterDirection.Input, _ClassHours);
            sph.DefineSqlParameter("@Classlimit", SqlDbType.Int, ParameterDirection.Input, _ClassLimit);
            sph.DefineSqlParameter("@InstructorLimit", SqlDbType.Int, ParameterDirection.Input, _InstructorLimit);
            sph.DefineSqlParameter("@RequireLiveFire", SqlDbType.Bit, ParameterDirection.Input, _RequireLiveFire);
            sph.DefineSqlParameter("@ClassNotes", SqlDbType.VarChar, ParameterDirection.Input, _ClassNotes);
            sph.DefineSqlParameter("@UserID", SqlDbType.VarChar, ParameterDirection.Input, loginuserid);
            var result = Convert.ToInt32(sph.ExecuteScalar());   // should return number of rows updated 

            if (result != 1) throw new ApplicationException("Unexpected database error: the record was not updated.");
            return retVal;
        }

        public List<FieldError> AddClass(int loginuserid)
        {
            List<FieldError> retVal = null;
           

            // set up connection and parameters for db update
            SqlParameterHelper sph = new SqlParameterHelper(ConnectionString.GetWriteConnectionString(), "AddClass", 9);
            sph.DefineSqlParameter("@className", SqlDbType.VarChar, ParameterDirection.Input, _ClassName);
            sph.DefineSqlParameter("@abbrev", SqlDbType.VarChar, ParameterDirection.Input, _Abbrev);
            sph.DefineSqlParameter("@ClassDesc", SqlDbType.VarChar, ParameterDirection.Input, _ClassDesc);
            sph.DefineSqlParameter("@classhours", SqlDbType.Int, ParameterDirection.Input, _ClassHours);
            sph.DefineSqlParameter("@ClassLimit", SqlDbType.Int, ParameterDirection.Input, _ClassLimit);
            sph.DefineSqlParameter("@InstructorLimit", SqlDbType.Int, ParameterDirection.Input, _InstructorLimit);
            sph.DefineSqlParameter("@RequireLiveFire", SqlDbType.Bit, ParameterDirection.Input, _RequireLiveFire);
            sph.DefineSqlParameter("@ClassNotes", SqlDbType.VarChar, ParameterDirection.Input, _ClassNotes);
            sph.DefineSqlParameter("@LoginUserID", SqlDbType.VarChar, ParameterDirection.Input, loginuserid);
            var result = Convert.ToInt32(sph.ExecuteScalar());  // should return the new id for the record

            if (result > 1)
            {
                _ClassID = result;
            }
            else
            {
                _ClassID = -1;
                throw new ApplicationException("Unexpected database error: the record could not be created.");
            }
            return retVal;

        }

        public string DeleteClass()
        {

            string retVal = "";

            // set up connection and parameters for db update
            SqlParameterHelper sph = new SqlParameterHelper(ConnectionString.GetWriteConnectionString(), "DeleteClass", 1);
            sph.DefineSqlParameter("@classID", SqlDbType.Int, ParameterDirection.Input, _ClassID);
            var result = Convert.ToInt32(sph.ExecuteScalar());  // should return number of rows deleted (hopefully it will = 1) 

            if (result != 1) throw new ApplicationException("Unexpected database error: the record could not be deleted.");

            // return empty string if success
            // can also return special messages - e.g., record could not be deleted because of some special business reason
            return retVal;
        }


        public int ToggleRequireLiveFire()
        {
            int retVal = 0;

            // set up connection and parameters for db update
            SqlParameterHelper sph = new SqlParameterHelper(ConnectionString.GetWriteConnectionString(), "ToggleRequireLiveFire", 1);
            sph.DefineSqlParameter("@ClassID", SqlDbType.Int, ParameterDirection.Input, _ClassID);
            retVal = Convert.ToInt32(sph.ExecuteScalar());   // should return number of rows updated 


            return retVal;
        }
        #endregion

    }

}
```